---
name: steam-audio-hearing-compensation
description: "Install and configure Valve's Steam Audio in a Unity project, then add an in-game per-ear hearing-compensation EQ with a settings UI. Use when a game needs HRTF spatial audio plus an accessibility option that corrects asymmetrical (left/right) hearing, or when importing the left/right EQ values from the corrie.dev Ear Balance Tuner into a Unity game such as a shooter. Covers Steam Audio setup (spatializer and ambisonic decoder plugins, Steam Audio Source, Spatialize), a thread-safe per-channel 8-band biquad EQ on the AudioListener, headroom/clip protection, share-code import, PlayerPrefs persistence, a code-built settings panel (screen-space or world-space for VR) and a centred-tone confidence check."
---

# Steam Audio + Per-Ear Hearing Compensation

A protocol and drop-in code for giving a Unity game two things at once:

1. **Proper spatial audio** via [Valve's Steam Audio](https://valvesoftware.github.io/steam-audio/doc/unity/index.html) — HRTF binaural
   rendering so footsteps, reloads and gunfire are placed around the player's head.
2. **Asymmetrical hearing compensation** — a per-channel, eight-band EQ applied *after*
   spatialisation, with an in-game settings panel, so a player whose ears differ can even
   out the mix instead of drifting toward their stronger side.

Most of us don't hear the same out of both ears, and a game's master equaliser applies the
**same** curve to both channels — useless for balance, because the problem is the
*difference between the ears*. This skill moves the hearing-aid idea off the stock equaliser
and into the audio engine, where a small boost can be applied to the weaker ear at the exact
frequencies where it is weaker. The bands and value range match the browser
**Ear Balance Tuner** at [corrie.dev](https://corrie.dev), so a player can run the test in a
browser and paste the resulting **share code** straight into the game.

## How to use this skill

An agent applying this skill to a Unity project should work in this order. Make every
behavioural change **non-destructive and player-toggleable** — compensation defaults to flat
(no change) and is opt-in.

1. **Detect.** Is Steam Audio already installed? Check for the scripting define
   `STEAMAUDIO_ENABLED` (Unity 2021.2+) or an `Assets/Plugins/SteamAudio` folder. Is an
   `AudioListener` present in the active scene? Is the project using an `AudioMixer` (see the
   routing caveat below)? What input system is active (legacy / new / both)? Is TextMeshPro
   present? Report findings before changing anything.
2. **Install Steam Audio** (Step 1) if it is not already present.
3. **Configure the project** (Step 1): set the spatializer and ambisonic decoder plugins, set
   the speaker mode to **Stereo**, and enable **Spatialize** on 3D audio sources.
4. **Add compensation** (Steps 2–4): drop the three C# files in, attach the filter to the
   `AudioListener`, and wire the settings panel into the game's options menu.
5. **Verify** (checklist at the end): play a centred tone and confirm it sits dead-centre;
   confirm boosts don't clip; confirm the share code from the browser tool round-trips.

Everything below is self-contained — the code depends only on Unity and (optionally) Steam
Audio. No separate package beyond Steam Audio itself is required.

---

## Step 1 — Install and configure Steam Audio

### Install the integration (idempotent)

Skip this whole section if `STEAMAUDIO_ENABLED` is defined or `Assets/Plugins/SteamAudio`
already exists.

1. Download the latest **Steam Audio Unity integration** from the GitHub releases:
   <https://github.com/ValveSoftware/steam-audio/releases> (the asset is
   `steamaudio_unity.zip`). Requires **Unity 2017.3 or later**.
2. Extract the zip and, inside the `unity` subfolder, import `SteamAudio.unitypackage`:
   - **Manual:** Unity menu **Assets → Import Package → Custom Package…**, select the file,
     keep everything ticked, **Import**.
   - **Headless:** with the editor closed,
     `Unity -batchmode -quit -projectPath <proj> -importPackage <path>/SteamAudio.unitypackage`.
     (Importing needs the editor *closed*; an agent driving a live editor should ask the user
     to import manually, or close/reopen.)
3. On Unity 2021.2+ the import adds `STEAMAUDIO_ENABLED` to the Scripting Define Symbols.
   Guard any Steam-Audio-specific code with `#if STEAMAUDIO_ENABLED`.

### Configure the project

Do this once Steam Audio is imported. The spatializer is set with the public, documented
`AudioSettings.SetSpatializerPluginName(string)`. **Do not hardcode the plugin name** — look
it up from the registered plugins (`GetSpatializerPluginNames`) so it keeps working across
Steam Audio versions. There is *no* script API for the ambisonic decoder or the default
speaker mode, so those are written to `ProjectSettings/AudioManager.asset` via
`SerializedObject` (field names differ by Unity version, so the helpers try each candidate and
log if none match — rather than silently no-op).

`Assets/Editor/SteamAudioHearingSetup.cs`:

```csharp
#if UNITY_EDITOR
using UnityEditor;
using UnityEngine;
using System.Linq;

public static class SteamAudioHearingSetup
{
    [MenuItem("Tools/Hearing Compensation/Configure Steam Audio + Listener")]
    public static void Configure()
    {
        // 1) Spatializer: pick the Steam Audio entry from the registered plugins (no hardcoded
        //    string) and set it with the public, documented API.
        string spat = AudioSettings.GetSpatializerPluginNames()
            .FirstOrDefault(n => n.ToLower().Contains("steam audio"));
        if (string.IsNullOrEmpty(spat))
        {
            Debug.LogError("Steam Audio spatializer not found. Import SteamAudio.unitypackage first.");
            return;
        }
        AudioSettings.SetSpatializerPluginName(spat);
        Debug.Log($"Spatializer set to '{spat}'.");

        // 2) Ambisonic decoder + default speaker mode: no script API, so edit AudioManager.asset.
        //    Field names vary by Unity version — try candidates and report if none match.
        var audioManager = AssetDatabase.LoadAllAssetsAtPath("ProjectSettings/AudioManager.asset")[0];
        var so = new SerializedObject(audioManager);

        // "Steam Audio Ambisonic Decoder" is the documented decoder name (only needed for
        // Ambisonic clips). Non-fatal if the field or plugin isn't present.
        TrySetString(so, new[] { "m_AmbisonicDecoderPlugin", "Ambisonic Decoder Plugin" },
                     "Steam Audio Ambisonic Decoder");

        // Per-ear correction assumes interleaved L/R, so force stereo output.
        // AudioSpeakerMode: Mono=1, Stereo=2, Quad=3, Surround=4, Mode5point1=5, Mode7point1=6.
        if (!TrySetInt(so, new[] { "m_DefaultSpeakerMode", "Default Speaker Mode" },
                       (int)AudioSpeakerMode.Stereo))
            Debug.LogWarning("Could not find the speaker-mode field — set Edit > Project Settings > " +
                             "Audio > Default Speaker Mode to Stereo manually.");
        so.ApplyModifiedProperties();

        // 3) Attach the compensation filter to the AudioListener in the open scene.
        var listener = Object.FindObjectOfType<AudioListener>();
        if (listener == null)
            Debug.LogWarning("No AudioListener in the active scene — add HearingCompensationFilter to it manually.");
        else if (listener.GetComponent<HearingCompensationFilter>() == null)
        {
            Undo.AddComponent<HearingCompensationFilter>(listener.gameObject);
            Debug.Log("Added HearingCompensationFilter to the AudioListener.");
        }
    }

    static bool TrySetString(SerializedObject so, string[] candidates, string val)
    {
        foreach (var name in candidates)
        {
            var p = so.FindProperty(name);
            if (p != null) { p.stringValue = val; return true; }
        }
        return false;
    }
    static bool TrySetInt(SerializedObject so, string[] candidates, int val)
    {
        foreach (var name in candidates)
        {
            var p = so.FindProperty(name);
            if (p != null) { p.intValue = val; return true; }
        }
        return false;
    }
}
#endif
```

### Enable spatialisation on sources

For each 3D sound (footsteps, gunfire, etc.):

- On the `AudioSource`, tick **Spatialize** (this gives default-HRTF binaural rendering) and
  set **Spatial Blend** to **3D**.
- Add a **Steam Audio Source** component (`Add Component → Steam Audio → Steam Audio Source`)
  only when you want extras — **Occlusion**, **Transmission**, **Reflections**, **Pathing**,
  **Air Absorption**, **Directivity**.
- Leave **Spatialize** *off* for Ambisonic clips and for 2D UI/music.

> **AudioMixer routing caveat.** `OnAudioFilterRead` on the `AudioListener` only sees sources
> that reach the listener directly. Sources routed through an `AudioMixer` group are mixed in
> the mixer graph and **bypass** the listener filter. If the project uses a mixer, either
> (a) apply this EQ as a custom mixer effect on the master group instead, or (b) route the
> compensation-relevant sources directly to the listener. The filter below logs a warning at
> startup if it detects sources with an `outputAudioMixerGroup`.

---

## Step 2 — The per-ear EQ (DSP + settings)

Two files. `HearingCompensation` holds the settings, persistence and share-code decode.
`HearingCompensationFilter` is the audio-thread DSP that sits on the `AudioListener`.

### Bands and range (must match the browser tool)

- **8 bands:** `250, 500, 1000, 2000, 4000, 6000, 8000, 10000` Hz.
- **Gain range:** −12 … +12 dB per band, per channel.
- **Share code:** `#eq` followed by 16 two-character base-36 pairs (8 left bands, then 8 right
  bands). Each pair decodes as `value36 / 2 - 12` dB. This is exactly what the Ear Balance
  Tuner's **Copy link to this tuning** button puts in the URL fragment — so the player copies
  that link and pastes the whole thing in; the importer strips the URL down to the code.
  (The "Copy values" button copies mapped slider units for a specific game, not this code.)

`Assets/Scripts/HearingCompensation.cs`:

```csharp
using UnityEngine;

/// Shared settings for the per-ear hearing-compensation EQ.
/// Bands and encoding match the corrie.dev Ear Balance Tuner.
public static class HearingCompensation
{
    public static readonly float[] Bands = { 250, 500, 1000, 2000, 4000, 6000, 8000, 10000 };

    // Per-channel gains in dB, index-aligned with Bands. 0 = no change.
    public static readonly float[] Left  = new float[8];
    public static readonly float[] Right = new float[8];

    public static bool Enabled = false;

    // Raised by the settings so the live filter rebuilds its coefficients (main thread only).
    public static System.Action OnChanged;

    const string Key = "hearcomp.v1";

    public static float ClampDb(float db) => Mathf.Clamp(db, -12f, 12f);

    public static void Changed()
    {
        for (int i = 0; i < 8; i++) { Left[i] = ClampDb(Left[i]); Right[i] = ClampDb(Right[i]); }
        OnChanged?.Invoke();
    }

    // ---- Persistence (PlayerPrefs; call only on the main thread) ----
    public static void Save()
    {
        PlayerPrefs.SetInt(Key + ".on", Enabled ? 1 : 0);
        PlayerPrefs.SetString(Key + ".code", ToShareCode());
        PlayerPrefs.Save();
    }

    public static void Load()
    {
        Enabled = PlayerPrefs.GetInt(Key + ".on", 0) == 1;
        var code = PlayerPrefs.GetString(Key + ".code", "");
        if (!string.IsNullOrEmpty(code)) ApplyShareCode(code);
        else Changed();
    }

    // ---- Share code (same format as the browser tool) ----
    // Accepts a full URL, a "#eq…" fragment, or the bare 32 characters.
    public static bool ApplyShareCode(string input)
    {
        if (string.IsNullOrEmpty(input)) return false;
        string s = input.Trim();

        int hash = s.LastIndexOf('#');
        if (hash >= 0) s = s.Substring(hash + 1);          // drop URL up to the fragment
        if (s.StartsWith("eq")) s = s.Substring(2);        // drop the "eq" prefix
        s = s.Trim();
        if (s.Length < 32) return false;

        var vals = new float[16];
        for (int i = 0; i < 16; i++)
        {
            int d0 = Base36(s[i * 2]);
            int d1 = Base36(s[i * 2 + 1]);
            if (d0 < 0 || d1 < 0) return false;
            vals[i] = ClampDb((d0 * 36 + d1) / 2f - 12f);  // mirrors parseInt(pair,36)/2 - 12
        }
        for (int i = 0; i < 8; i++) { Left[i] = vals[i]; Right[i] = vals[i + 8]; }
        Changed();
        return true;
    }

    public static string ToShareCode()
    {
        var sb = new System.Text.StringBuilder("eq");
        for (int i = 0; i < 8; i++) sb.Append(Enc(Left[i]));
        for (int i = 0; i < 8; i++) sb.Append(Enc(Right[i]));
        return sb.ToString();
    }

    static string Enc(float db)
    {
        int n = Mathf.RoundToInt((ClampDb(db) + 12f) * 2f);     // 0..48
        char a = Base36Char(n / 36), b = Base36Char(n % 36);
        return new string(new[] { a, b });
    }

    static int Base36(char c)
    {
        if (c >= '0' && c <= '9') return c - '0';
        if (c >= 'a' && c <= 'z') return c - 'a' + 10;
        if (c >= 'A' && c <= 'Z') return c - 'A' + 10;
        return -1;
    }
    static char Base36Char(int v) => (char)(v < 10 ? '0' + v : 'a' + (v - 10));
}
```

### The listener DSP

`OnAudioFilterRead` runs on the **audio thread**. The rules this code follows:

- Coefficients are computed on the **main thread** (`Rebuild`) and published as a single
  reference assignment (`volatile EqBank _bank`). The audio thread reads it once per buffer.
- Filter **state** (the `z⁻¹` history) is owned by the audio thread and never swapped, so it
  stays continuous across coefficient changes — no clicks.
- The sample rate is cached and refreshed in `OnAudioConfigurationChanged`.
- A **global pre-gain** of `−(largest boost)` keeps peak boosts from clipping the master bus,
  and a gentle soft-clip is a final safety net. This is safe because, per the measurement,
  only the *difference* between the ears matters — attenuating the whole signal to make
  headroom for one ear's boost preserves the balance.

`Assets/Scripts/HearingCompensationFilter.cs`:

```csharp
using UnityEngine;

/// Per-channel 8-band peaking EQ applied to the final stereo mix on the AudioListener.
[RequireComponent(typeof(AudioListener))]
public class HearingCompensationFilter : MonoBehaviour
{
    // Immutable coefficient set, swapped in atomically by reference.
    class EqBank
    {
        public readonly BiquadCoeffs[] L, R;
        public readonly float preGain;
        public readonly bool bypass;
        public EqBank(BiquadCoeffs[] l, BiquadCoeffs[] r, float pre, bool bp)
        { L = l; R = r; preGain = pre; bypass = bp; }
    }

    struct BiquadCoeffs { public float b0, b1, b2, a1, a2; } // normalised: a0 = 1
    struct BiquadState  { public float x1, x2, y1, y2; }

    volatile EqBank _bank;               // read on audio thread, written on main thread
    BiquadState[] _sl, _sr;              // persistent state, audio thread only
    int _sampleRate;

    void OnEnable()
    {
        _sl = new BiquadState[8];
        _sr = new BiquadState[8];
        _sampleRate = AudioSettings.outputSampleRate;
        HearingCompensation.OnChanged += Rebuild;
        HearingCompensation.Load();
        Rebuild();
        WarnIfMixerRouted();
    }

    void OnDisable() { HearingCompensation.OnChanged -= Rebuild; }

    void OnAudioConfigurationChanged(bool deviceWasChanged)
    {
        _sampleRate = AudioSettings.outputSampleRate;
        Rebuild();
    }

    // ---- Main thread: build coefficients and publish them ----
    void Rebuild()
    {
        if (!HearingCompensation.Enabled) { _bank = new EqBank(null, null, 1f, true); return; }

        float maxBoost = 0f;
        for (int i = 0; i < 8; i++)
        {
            maxBoost = Mathf.Max(maxBoost, HearingCompensation.Left[i], HearingCompensation.Right[i]);
        }
        float preGain = maxBoost > 0f ? Mathf.Pow(10f, -maxBoost / 20f) : 1f; // headroom for the loudest band

        var l = new BiquadCoeffs[8];
        var r = new BiquadCoeffs[8];
        for (int i = 0; i < 8; i++)
        {
            float q = QForBand(i);
            l[i] = Peaking(HearingCompensation.Bands[i], _sampleRate, HearingCompensation.Left[i],  q);
            r[i] = Peaking(HearingCompensation.Bands[i], _sampleRate, HearingCompensation.Right[i], q);
        }
        _bank = new EqBank(l, r, preGain, false);
    }

    // Octave-spaced bands up to 4 kHz get a ~1-octave Q. The top bands (6/8/10 kHz) are only
    // ~2 kHz apart, so they use a NARROWER (higher-Q) filter — a wide filter there would
    // overlap its neighbours and sum into a bump across 6–10 kHz.
    static float QForBand(int i) => i < 5 ? 1.4f : 3.0f;

    // RBJ cookbook peaking EQ.
    static BiquadCoeffs Peaking(float f0, int fs, float gainDb, float q)
    {
        float A = Mathf.Pow(10f, gainDb / 40f);
        float w0 = 2f * Mathf.PI * f0 / fs;
        float cos = Mathf.Cos(w0);
        float alpha = Mathf.Sin(w0) / (2f * q);

        float b0 = 1f + alpha * A;
        float b1 = -2f * cos;
        float b2 = 1f - alpha * A;
        float a0 = 1f + alpha / A;
        float a1 = -2f * cos;
        float a2 = 1f - alpha / A;

        return new BiquadCoeffs {
            b0 = b0 / a0, b1 = b1 / a0, b2 = b2 / a0, a1 = a1 / a0, a2 = a2 / a0
        };
    }

    // ---- Audio thread ----
    void OnAudioFilterRead(float[] data, int channels)
    {
        var bank = _bank;                 // single volatile read
        if (bank == null || bank.bypass) return;
        if (channels != 2) return;        // per-ear correction needs interleaved stereo

        float pre = bank.preGain;
        for (int n = 0; n < data.Length; n += 2)
        {
            float l = data[n]     * pre;
            float r = data[n + 1] * pre;
            for (int b = 0; b < 8; b++)
            {
                l = Process(bank.L[b], ref _sl[b], l);
                r = Process(bank.R[b], ref _sr[b], r);
            }
            // Gentle safety limiter (only engages near full scale).
            data[n]     = SoftClip(l);
            data[n + 1] = SoftClip(r);
        }
    }

    static float Process(BiquadCoeffs c, ref BiquadState s, float x)
    {
        float y = c.b0 * x + c.b1 * s.x1 + c.b2 * s.x2 - c.a1 * s.y1 - c.a2 * s.y2;
        s.x2 = s.x1; s.x1 = x;
        s.y2 = s.y1; s.y1 = y;
        return y;
    }

    static float SoftClip(float x)
    {
        if (x > 1f || x < -1f) return (float)System.Math.Tanh(x);
        return x;
    }

    void WarnIfMixerRouted()
    {
        foreach (var src in FindObjectsOfType<AudioSource>())
        {
            if (src.outputAudioMixerGroup != null)
            {
                Debug.LogWarning("[HearingCompensation] Some AudioSources route through an AudioMixer " +
                    "and will BYPASS the listener EQ. Apply the EQ as a mixer effect on the master group " +
                    "instead, or route those sources directly to the AudioListener.");
                return;
            }
        }
    }
}
```

---

## Step 3 — Settings UI (built in code)

Hand-written prefab YAML is unreliable, so the panel is built entirely in C# — drop the file
in, add the component to any active GameObject, and call `Toggle()` from the options menu.
It uses **legacy `UnityEngine.UI`** (no TextMeshPro dependency), detects the active **input
system** for the `EventSystem`, and can render **screen-space** or **world-space** (for VR,
where a screen-space overlay is invisible in the headset).

`Assets/Scripts/HearingCompensationUI.cs`:

```csharp
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.EventSystems;
#if ENABLE_INPUT_SYSTEM && !ENABLE_LEGACY_INPUT_MANAGER
using UnityEngine.InputSystem.UI;
#endif

public class HearingCompensationUI : MonoBehaviour
{
    [Tooltip("World-space canvas for VR; screen-space overlay for flat screens.")]
    public bool worldSpace = false;
    public Transform worldAnchor;          // optional: where to place the VR panel

    Canvas _canvas;
    Slider[] _sl = new Slider[8];
    Slider[] _sr = new Slider[8];
    Text[] _vl = new Text[8];
    Text[] _vr = new Text[8];
    HearingTestTone _tone;
    Font _font;

    // The built-in font was renamed in Unity 2022.2; GetBuiltinResource throws on an unknown
    // name, so pick by version and cache it once (Unity's fake-null breaks the ?? operator).
    Font UIFont()
    {
        if (_font != null) return _font;
#if UNITY_2022_2_OR_NEWER
        _font = Resources.GetBuiltinResource<Font>("LegacyRuntime.ttf");
#else
        _font = Resources.GetBuiltinResource<Font>("Arial.ttf");
#endif
        return _font;
    }

    void Start()
    {
        EnsureEventSystem();
        Build();
        _canvas.gameObject.SetActive(false);
        _tone = gameObject.AddComponent<HearingTestTone>();
    }

    public void Toggle() => _canvas.gameObject.SetActive(!_canvas.gameObject.activeSelf);

    void EnsureEventSystem()
    {
        if (FindObjectOfType<EventSystem>() != null) return;
        var es = new GameObject("EventSystem").AddComponent<EventSystem>();
#if ENABLE_INPUT_SYSTEM && !ENABLE_LEGACY_INPUT_MANAGER
        es.gameObject.AddComponent<InputSystemUIInputModule>();
#else
        es.gameObject.AddComponent<StandaloneInputModule>();
#endif
    }

    void Build()
    {
        var go = new GameObject("HearingCompensationCanvas");
        _canvas = go.AddComponent<Canvas>();
        go.AddComponent<GraphicRaycaster>();
        var scaler = go.AddComponent<CanvasScaler>();
        scaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
        scaler.referenceResolution = new Vector2(1280, 720);

        if (worldSpace)
        {
            _canvas.renderMode = RenderMode.WorldSpace;
            var rt = _canvas.GetComponent<RectTransform>();
            rt.sizeDelta = new Vector2(1000, 640);
            rt.localScale = Vector3.one * 0.0012f;              // ~1.2 m wide
            if (worldAnchor) { rt.position = worldAnchor.position; rt.rotation = worldAnchor.rotation; }
        }
        else _canvas.renderMode = RenderMode.ScreenSpaceOverlay;

        var panel = Panel(go.transform, new Vector2(680, 560));
        Label(panel, "EAR BALANCE — per-channel correction", 22, new Vector2(0, 250));

        // Enable toggle.
        var en = Toggle(panel, "Enable compensation", new Vector2(-180, 210), HearingCompensation.Enabled);
        en.onValueChanged.AddListener(v => { HearingCompensation.Enabled = v; HearingCompensation.Changed(); });

        // Per-band sliders, Left (blue) then Right (amber).
        for (int i = 0; i < 8; i++)
        {
            float y = 150 - i * 34;
            string band = HearingCompensation.Bands[i] >= 1000
                ? (HearingCompensation.Bands[i] / 1000) + "k" : HearingCompensation.Bands[i].ToString();
            Label(panel, band + " Hz", 14, new Vector2(-300, y), TextAnchor.MiddleRight, 70);

            int idx = i;
            _sl[i] = BandSlider(panel, new Vector2(-150, y), new Color(0.03f, 0.67f, 0.96f),
                HearingCompensation.Left[i], v => { HearingCompensation.Left[idx] = v; HearingCompensation.Changed(); Refresh(); });
            _vl[i] = Label(panel, "", 13, new Vector2(-20, y), TextAnchor.MiddleLeft, 40);

            _sr[i] = BandSlider(panel, new Vector2(120, y), new Color(0.96f, 0.65f, 0.14f),
                HearingCompensation.Right[i], v => { HearingCompensation.Right[idx] = v; HearingCompensation.Changed(); Refresh(); });
            _vr[i] = Label(panel, "", 13, new Vector2(250, y), TextAnchor.MiddleLeft, 40);
        }

        // Share-code import (paste the code from the browser Ear Balance Tuner).
        var field = InputField(panel, "Paste share code (#eq…) or URL", new Vector2(-150, -170), 320);
        Button(panel, "Import", new Vector2(120, -170), () =>
        {
            if (HearingCompensation.ApplyShareCode(field.text)) { PushToSliders(); Refresh(); }
            else Debug.LogWarning("Share code not recognised.");
        });

        // Centred-tone confidence check — each press steps to the next band (mirrors the
        // browser tool's per-band "Both" check). The button label shows the current band.
        Button toneBtn = null;
        toneBtn = Button(panel, "Play centred tone", new Vector2(-150, -220),
            () => { var lbl = _tone.PlayCentred(); toneBtn.GetComponentInChildren<Text>().text = lbl; });
        Button(panel, "Reset flat", new Vector2(20, -220), () =>
        {
            for (int i = 0; i < 8; i++) { HearingCompensation.Left[i] = 0; HearingCompensation.Right[i] = 0; }
            HearingCompensation.Changed(); PushToSliders(); Refresh();
        });
        Button(panel, "Save", new Vector2(190, -220), () => HearingCompensation.Save());

        PushToSliders();
        Refresh();
    }

    void PushToSliders()
    {
        for (int i = 0; i < 8; i++) { _sl[i].SetValueWithoutNotify(HearingCompensation.Left[i]);
                                      _sr[i].SetValueWithoutNotify(HearingCompensation.Right[i]); }
    }
    void Refresh()
    {
        for (int i = 0; i < 8; i++)
        {
            _vl[i].text = Sign(HearingCompensation.Left[i]);
            _vr[i].text = Sign(HearingCompensation.Right[i]);
        }
    }
    static string Sign(float v) => (v > 0 ? "+" : "") + v.ToString("0.#") + " dB";

    // ---------- tiny uGUI builders ----------
    RectTransform Panel(Transform parent, Vector2 size)
    {
        var go = new GameObject("Panel", typeof(Image));
        go.transform.SetParent(parent, false);
        go.GetComponent<Image>().color = new Color(1, 1, 1, 0.97f);
        var rt = go.GetComponent<RectTransform>(); rt.sizeDelta = size;
        return rt;
    }
    Text Label(Transform p, string s, int size, Vector2 pos,
               TextAnchor anchor = TextAnchor.MiddleCenter, float width = 420)
    {
        var go = new GameObject("Label", typeof(Text));
        go.transform.SetParent(p, false);
        var t = go.GetComponent<Text>();
        t.text = s; t.fontSize = size; t.alignment = anchor;
        t.color = new Color(0, 0, 0, 0.87f);
        t.font = UIFont();
        var rt = go.GetComponent<RectTransform>();
        rt.anchoredPosition = pos; rt.sizeDelta = new Vector2(width, 28);
        return t;
    }
    Slider BandSlider(Transform p, Vector2 pos, Color fill, float value, UnityEngine.Events.UnityAction<float> cb)
    {
        var go = new GameObject("Slider", typeof(Slider), typeof(Image));
        go.transform.SetParent(p, false);
        go.GetComponent<Image>().color = new Color(0, 0, 0, 0.08f);
        var rt = go.GetComponent<RectTransform>(); rt.anchoredPosition = pos; rt.sizeDelta = new Vector2(240, 18);

        var fillGo = new GameObject("Fill", typeof(Image));
        fillGo.transform.SetParent(go.transform, false);
        fillGo.GetComponent<Image>().color = fill;
        var fr = fillGo.GetComponent<RectTransform>();
        fr.anchorMin = new Vector2(0, 0); fr.anchorMax = new Vector2(1, 1); fr.sizeDelta = Vector2.zero;

        var handle = new GameObject("Handle", typeof(Image));
        handle.transform.SetParent(go.transform, false);
        handle.GetComponent<Image>().color = Color.white;
        handle.GetComponent<RectTransform>().sizeDelta = new Vector2(14, 24);

        var s = go.GetComponent<Slider>();
        s.fillRect = fr; s.handleRect = handle.GetComponent<RectTransform>();
        s.direction = Slider.Direction.LeftToRight;
        s.minValue = -12; s.maxValue = 12; s.wholeNumbers = false; s.value = value;
        s.onValueChanged.AddListener(cb);
        return s;
    }
    Toggle Toggle(Transform p, string label, Vector2 pos, bool on)
    {
        var go = new GameObject("Toggle", typeof(Toggle), typeof(Image));
        go.transform.SetParent(p, false);
        var bg = go.GetComponent<Image>();                    // the box (always visible)
        bg.color = new Color(0, 0, 0, 0.15f);
        var rt = go.GetComponent<RectTransform>(); rt.anchoredPosition = pos; rt.sizeDelta = new Vector2(24, 24);

        // Checkmark is a child; Unity fades the Toggle.graphic when off, so the graphic must be
        // the checkmark (hidden when off), NOT the background (which would vanish when off).
        var check = new GameObject("Check", typeof(Image));
        check.transform.SetParent(go.transform, false);
        check.GetComponent<Image>().color = new Color(0.26f, 0.72f, 0.51f);
        var cr = check.GetComponent<RectTransform>();
        cr.anchorMin = new Vector2(0.15f, 0.15f); cr.anchorMax = new Vector2(0.85f, 0.85f); cr.sizeDelta = Vector2.zero;

        var t = go.GetComponent<Toggle>();
        t.targetGraphic = bg; t.graphic = check.GetComponent<Image>(); t.isOn = on;
        Label(p, label, 15, pos + new Vector2(130, 0), TextAnchor.MiddleLeft, 230);
        return t;
    }
    Button Button(Transform p, string label, Vector2 pos, UnityEngine.Events.UnityAction cb)
    {
        var go = new GameObject("Button", typeof(Image), typeof(Button));
        go.transform.SetParent(p, false);
        go.GetComponent<Image>().color = new Color(0.26f, 0.72f, 0.51f);
        var rt = go.GetComponent<RectTransform>(); rt.anchoredPosition = pos; rt.sizeDelta = new Vector2(150, 34);
        var l = Label(go.transform, label, 14, Vector2.zero, TextAnchor.MiddleCenter, 150);
        l.color = Color.white;
        go.GetComponent<Button>().onClick.AddListener(cb);
        return go.GetComponent<Button>();
    }
    InputField InputField(Transform p, string placeholder, Vector2 pos, float width)
    {
        var go = new GameObject("Input", typeof(Image), typeof(InputField));
        go.transform.SetParent(p, false);
        go.GetComponent<Image>().color = Color.white;
        var rt = go.GetComponent<RectTransform>(); rt.anchoredPosition = pos; rt.sizeDelta = new Vector2(width, 32);
        var txt = Label(go.transform, "", 14, Vector2.zero, TextAnchor.MiddleLeft, width - 16);
        var ph  = Label(go.transform, placeholder, 14, Vector2.zero, TextAnchor.MiddleLeft, width - 16);
        ph.color = new Color(0, 0, 0, 0.4f);
        var f = go.GetComponent<InputField>();
        f.textComponent = txt; f.placeholder = ph;
        return f;
    }
}
```

> **VR interaction.** A world-space canvas with only a `GraphicRaycaster` won't receive
> controller rays. If the project uses the **XR Interaction Toolkit**, set `worldSpace = true`,
> then on the canvas replace/supplement the raycaster with a `TrackedDeviceGraphicRaycaster`,
> add an `XRUIInputModule` to the `EventSystem`, and assign the canvas's **event camera**. Keep
> the panel in the comfortable horizontal band in front of the player (see the companion
> `2d-to-vr-interaction` skill).

---

## Step 4 — The centred-tone confidence check

The real test isn't the numbers — it's whether a corrected tone sits dead-centre in the
player's head, exactly like the **Both** button in the browser tool. This generates a 1 kHz
tone procedurally and plays it through the same listener filter.

`Assets/Scripts/HearingTestTone.cs`:

```csharp
using UnityEngine;

/// Procedural centred test tone — plays through the AudioListener EQ so the player can
/// nudge sliders until a centred sound actually sits centred.
[RequireComponent(typeof(AudioSource))]
public class HearingTestTone : MonoBehaviour
{
    volatile bool _playing;
    volatile float _freq = 1000f;
    int _band = -1;
    double _phase;

    void Awake()
    {
        // A looping silent clip keeps this source in the audio chain so OnAudioFilterRead
        // fires; we add the sine into the (zeroed) buffer. As a normal 2D source it flows
        // to the AudioListener and through HearingCompensationFilter — so the tone is EQ'd.
        int sr = AudioSettings.outputSampleRate;
        var src = GetComponent<AudioSource>();
        src.clip = AudioClip.Create("silence", sr, 1, sr, false); // zero-filled
        src.loop = true; src.spatialBlend = 0f; src.playOnAwake = false; src.volume = 0.3f;
        src.Play();
    }

    // Each press advances to the next band (corrections mostly sit at 4–8 kHz, so a single
    // 1 kHz tone wouldn't exercise them). After the last band, stop.
    public string PlayCentred()
    {
        _band++;
        if (_band >= HearingCompensation.Bands.Length) { _band = -1; _playing = false; return "Play centred tone"; }
        _freq = HearingCompensation.Bands[_band];
        _phase = 0; _playing = true;
        float f = HearingCompensation.Bands[_band];
        return "Tone: " + (f >= 1000 ? (f / 1000) + "k" : f.ToString()) + " Hz ▶";
    }

    void OnAudioFilterRead(float[] data, int channels)
    {
        if (!_playing) return;
        double inc = 2.0 * System.Math.PI * _freq / AudioSettings.outputSampleRate;
        for (int n = 0; n < data.Length; n += channels)
        {
            float s = (float)System.Math.Sin(_phase) * 0.25f;
            _phase += inc;
            for (int c = 0; c < channels; c++) data[n + c] += s;   // identical L/R
        }
    }
}
```

> This is a normal 2D `AudioSource`, so it reaches the `AudioListener` and is processed by
> `HearingCompensationFilter` — the tone you hear is already corrected. Step through the bands;
> if any one leans to a side, that band's correction is still off, so nudge its slider and
> replay. (This mirrors the browser tool's per-band **Both** check.)

---

## Caveats and expectations

- **It's a comfort/accessibility tool, not a hearing test.** It corrects the *relative
  balance* between the ears, which is exactly what evens out game audio. Persistent
  differences, ringing or pain belong with an audiologist, not an EQ slider.
- **Headphones only.** Per-channel correction is meaningless over speakers, which can't
  isolate an ear. The game should say so near this setting.
- **Stereo output.** The filter no-ops on non-stereo output; Step 1 forces Stereo, which also
  suits Steam Audio's binaural output.
- **Default off.** Compensation starts flat and is opt-in — never force it on.
- **Mixer routing** (see Step 1): if sources go through an `AudioMixer`, apply the EQ as a
  master-group mixer effect instead of relying on the listener filter.

## Checklist

- [ ] Steam Audio imported; `STEAMAUDIO_ENABLED` defined (2021.2+)
- [ ] Spatializer **and** ambisonic decoder plugins set to the Steam Audio entries
- [ ] Default speaker mode = **Stereo**
- [ ] **Spatialize** ticked and Spatial Blend = 3D on positional sources
- [ ] `HearingCompensationFilter` on the `AudioListener`
- [ ] Mixer routing checked — EQ actually reaches the final mix (warning clear)
- [ ] Settings panel reachable in-game (world-space canvas for VR)
- [ ] Share code from the browser Ear Balance Tuner imports and round-trips
- [ ] Centred tone sits dead-centre after correction
- [ ] Max boost doesn't clip (pre-gain + soft-clip working)
- [ ] Setting persists across sessions (PlayerPrefs) and defaults to flat/off

---

Pairs with the browser **Ear Balance Tuner** at [corrie.dev](https://corrie.dev) — measure in
the browser, paste the share code into the game. Source: Dr Corrie Green, CJG Studio.

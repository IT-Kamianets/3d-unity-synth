# AI.md: 3d-unity-synth (for coding agents)

`com.itkamianets.3d-unity-synth` is procedural sound for games on the IT-Kamianets 3D Engine: short clips built from a function of time
and a small sound board, so a game ships no audio files. It depends on no other package of ours. Namespace and
assembly `ITKamianets.Engine.Synth` (Runtime only). Unity 6000.6. Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/Tone.cs` | static `Tone`: `const int Rate = 22050`; `Build(string name, float seconds, Func<float, float> wave)` returns a mono `AudioClip` whose sample at time t is `wave(t)` clamped to -1..1; `Envelope(t, length, attack = 0.004f)` is a fast attack then a decay over most of the length; `Noise(System.Random)` is white noise in -1..1. |
| `Runtime/SoundBoard.cs` | `sealed class SoundBoard : MonoBehaviour`: `MasterVolume` (default 0.8) and `SfxVolume` (default 0.9) as read-only properties; `Init(AudioClip ambient, AudioClip[] clips, float ambientGain = 0.3f)`; `SetVolumes(master, sfx)` (both clamped to 0..1); `Play(int id, float volume = 1f)`. |
| `Runtime/ITKamianets.Engine.Synth.asmdef` | The Runtime assembly, no references. |

## Usage rules

- A game keeps its own list of sounds (an enum cast to `int`) and its own recipes; this package has only the parts
  they all repeat. Do not add game sounds or recipes here.
- Build clips once at start (`Tone.Build` fills the whole clip on the main thread) and pass them to `Init`;
  `Play(id)` takes the index into the `clips` array.
- Seed the `System.Random` you give `Tone.Noise` when the sound must be repeatable.
- Add `SoundBoard` to one GameObject; `Init` adds the two `AudioSource` components itself.

## Traps

- `Play` does nothing while `MasterVolume * SfxVolume` is 0 or the id is out of range, so a muted game behaves
  like an unmuted one apart from the sound. It never throws for a bad id.
- The ambience volume is `MasterVolume * ambientGain` and ignores `SfxVolume`. `ambientGain` is set by `Init`
  and not by `SetVolumes`; call `Init` again to change it.
- `Init` can be called again to replace the clips: the two `AudioSource` components are made only once.
- Clips are mono at 22.05 kHz (`Tone.Rate`); a wave that needs higher pitches than about 11 kHz aliases.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and run the Test Runner (EditMode and PlayMode)
in Unity 6000.6 before opening a pull request and say so in it.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.

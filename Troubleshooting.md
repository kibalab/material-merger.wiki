# Troubleshooting

[English](Troubleshooting) | [한국어](Troubleshooting-KO) | [日本語](Troubleshooting-JA)

## Common Issues

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Build & Apply` button disabled | Root not assigned or no scan result | Assign Root and run `Scan` |
| `No scan results` | Scan data is empty | Run `Scan` first |
| `No enabled Material Plans` | All groups disabled | Enable groups or use `Enable All` |
| Output folder error | Folder is outside Assets | Select a folder under `Assets/...` |
| `Sample material is required...` | Policy is sample-based but sample is missing | Assign sample material or change policy |
| NDMF auto-merge not running | Missing/disabled profile or missing NDMF | Add `MaterialMergeProfile` and check NDMF options |

## When output looks wrong

1. Re-run scan to refresh group state
2. Check group `enabled` states
3. Verify property `Action/Target`
4. Verify diff policy
5. Check generated assets and log asset in output folder

## Log check

- Use bottom `Log Console` for step-by-step logs
- Check `MultiAtlasLog_*.asset` in output folder

<img width="892" height="742" alt="Log Console showing info warning and error logs" src="https://github.com/user-attachments/assets/1956a485-3c1c-4125-8121-f730f3da02fd" />

## Safe reset flow

1. Remove output folder (`Assets/_Generated/MultiAtlas` or custom output)
2. Run `Scan` again on target root
3. Re-validate with minimal settings and `Build & Apply`

## Related

- [Unity Quick Start](Unity-Quick-Start)
- [Material Plan Guide](Material-Plan-Guide)
- [VRChat Guide](VRChat-Guide)

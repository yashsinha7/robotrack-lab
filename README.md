# RoboTrack Lab

Static browser-based Arduino robot car simulator for learning line following, ultrasonic obstacle stopping, PWM motor control, sensor calibration, and telemetry.

## Deploy on GitHub Pages

1. Create a GitHub repository for this simulator.
2. Put `index.html`, `.nojekyll`, and `README.md` at the repository root.
3. In repository Settings, open Pages and choose to deploy from the `main` branch and `/ (root)`.
4. Wait for the Pages deployment to finish; GitHub will provide the site URL.

The app is client-side. PDF and DOCX track briefs are read in the browser. The Arduino Cloud button opens the official editor for a manual Verify step; the in-page sketch runner is a limited simulator, not the full Arduino compiler.

## Physical Arduino telemetry

The optional Web Serial panel reads CSV telemetry from an already-uploaded sketch. It does not upload firmware. The example serial row is:

```text
left,center,right,rangeCm,leftPWM,rightPWM
```

## Files

- `index.html` — complete standalone simulator
- `.nojekyll` — disables Jekyll processing on GitHub Pages

# ARSE: Acoustic Response and System Evaluator

ARSE is a browser-based audio measurement dashboard for Q-SYS. It connects to a Q-SYS Core and shows live frequency response, phase, impulse response and SPL, with the controls you need to take a measurement.

![ARSE dashboard with impulse response, phase and magnitude graphs on the left, and SPL, gain, delay, averaging and pink noise controls on the right](docs/images/dashboard.png)

*The dashboard connected to a Core, before a measurement signal is present.*

The Core does all the signal processing. The web app reads the results from three standard Q-SYS components and writes your control changes back, using the [`@q-sys/qrwc`](https://www.npmjs.com/package/@q-sys/qrwc) library (Q-SYS Remote WebSocket Control).

It was written as a demonstration for the Q-SYS UK Developer Summit 2025. You can use it as a measurement tool, or as a worked example of building a custom Q-SYS interface with Angular.

## What it does

**Graphs**

- **Impulse response**
- **Phase**
- **Magnitude**, with coherence
- **RTA** (real-time analyser), which shares a panel with Magnitude. Use the toggle in the header to switch between them.

**Freeze**, in the header, holds a copy of the current traces on screen so you can compare them with the live ones.

**Controls**

| Panel | What you can do |
| --- | --- |
| SPL Monitor | Read the current and maximum level, calibrate, reset the maximum, and set hold time and time weighting |
| Gain | Set or bypass the measurement gain |
| Delay | Set the reference delay, or let Q-SYS find it with **Auto Set** |
| Averaging | Set the averaging time for the magnitude (MAG) and RTA graphs separately |
| Pink Noise | Turn the test signal on or off and set its level |

## Requirements

- A Q-SYS Core that your computer can reach over the network
- Q-SYS Designer 10.0 or later. The sample design was saved in 10.5.2, so use that version or later to open it.
- [Node.js](https://nodejs.org/) 22.22.3 or later in the 22.x line, 24.15 or later in the 24.x line, or 26 and above
- A measurement microphone connected to the Q-SYS system, for real acoustic measurements

## Getting started

### 1. Load the Q-SYS design

Open [`HTML5 Sample Project.qsys`](q-sys_design_files/HTML5%20Sample%20Project.qsys) in Q-SYS Designer, change the Core and audio I/O to match your hardware, then save it to your Core and run it.

To use your own design instead, see [Using your own design](#using-your-own-design).

### 2. Get the code

```bash
git clone https://github.com/ColinHasted/Q-SYS-UK-Dev-Summit-2025_HTML5-Audio-Measurement-Suite.git
cd Q-SYS-UK-Dev-Summit-2025_HTML5-Audio-Measurement-Suite
npm install
```

### 3. Set your Core's address

Copy the settings template:

```bash
cp src/environments/environment.example.ts src/environments/environment.ts
```

Then edit `src/environments/environment.ts`:

- `host`: the Core's IP address or hostname.
- `apiKey`: the Core's QRC access key. Set it to `''` if the Core does not have access control enabled.

The app does not build without this file. Git ignores it, so your settings stay on your machine.

### 4. Run the app

```bash
npm start
```

Open <http://localhost:4200/>. The graphs and levels start updating once the app connects to the Core.

## Taking a measurement

> **Protect your hearing and your loudspeakers.** Set the pink noise to a low level before you turn it on, then raise it gradually.

1. Place the microphone at the listening position.
2. Turn on **Pink Noise** and raise the level until it is clearly above the background noise.
3. Press **Auto Set** in the Delay panel to align the reference signal with the microphone signal.
4. Adjust **Gain** until the magnitude trace sits around 0 dB.
5. Increase the **Averaging** times if the traces are too jumpy to read.
6. Press **Freeze**, make a change to your system, and compare the new trace with the frozen one.

SPL readings are only meaningful after you calibrate the meter for your microphone.

## Using your own design

Add these three components to your design. The names must match exactly, including capitals, and each component's **Script Access** property must allow external access (**External** or **All**).

| Q-SYS component | Component name |
| --- | --- |
| Responsalyzer | `Responsalyzer` |
| Pink Noise Generator | `Pink_Noise_Generator` |
| A-Weighted SPL Meter | `SPLMeter` |

In the Responsalyzer, the reference input takes the signal you send to the loudspeakers and the measurement input takes the microphone.

To use different names, change them in both places:

- the `componentFilter` list in [`qrwc-angular-service.ts`](src/app/services/qrwc-angular-service.ts)
- where each component is created: [`app.ts`](src/app/app.ts), [`pink-noise.component.ts`](src/app/responsalyzer/pink-noise/pink-noise.component.ts) and [`spl.component.ts`](src/app/responsalyzer/spl/spl.component.ts)

## URL options

| Option | Purpose | Example |
| --- | --- | --- |
| `host` | Connect to a different Core | `http://localhost:4200/?host=192.168.1.50` |
| `poll` | Set how often the app polls the Core, in milliseconds (default 200) | `http://localhost:4200/?poll=500` |

The access key is only ever sent to the `host` set in `environment.ts`. A Core chosen through the URL therefore only works if it has no access control.

## Building and hosting

```bash
npm run build
```

Copy the contents of `dist/q-sys-html5-demo/browser/` to the root of any static web server.

> **Anyone who can open the app can read the access key.** It is compiled into the JavaScript. By default the app also connects over `ws://`, which sends the key across the network unencrypted. Host the app on a trusted network only, and do not publish a build that contains a key.

If you serve the app over HTTPS, browsers will normally block its `ws://` connection. Set `host` to a `wss://` address instead, which requires a certificate on the Core that the browser trusts.

## Troubleshooting

Open the browser's developer console first, as connection errors are reported there and not on the page.

| Problem | Things to check |
| --- | --- |
| Build fails because `environments/environment` cannot be found | Create `environment.ts` as described in [step 3](#3-set-your-cores-address). |
| The app never connects | Check that the Core address is right, the design is running, and your computer can reach the Core. |
| Console shows `QRWC failed to connect` | Check the access key. |
| Connected, but a panel does nothing | Check that component's name and Script Access setting. |
| Graphs update but look like noise | Check the microphone and reference signals in Q-SYS Designer, then press **Auto Set**. |

If the connection drops, the app reconnects by itself. It also reloads when a different design is started on the Core.

## For developers

The app uses Angular 22 with signals, and [Chart.js](https://www.chartjs.org/) for the graphs.

| Path | Contents |
| --- | --- |
| [`src/app/services/qrwc-angular-service.ts`](src/app/services/qrwc-angular-service.ts) | Connects to the Core and exposes Q-SYS controls as Angular signals |
| [`src/app/services/components/`](src/app/services/components/) | One class for each Q-SYS component |
| [`src/app/responsalyzer/`](src/app/responsalyzer/) | The graphs and control panels |
| [`src/app/shared/`](src/app/shared/) | Reusable interface elements |
| [`q-sys_design_files/`](q-sys_design_files/) | The sample Q-SYS design |

To reuse the approach in your own project, start with `bindControl()`. It links a named Q-SYS control to a signal that updates live and can be written to:

```ts
const gain = this.qrwc.bindControl('MyGain', 'gain', 0);

gain();            // read the current value
gain.setValue(-6); // change it on the Core
```

Call it from an Angular injection context, such as a component's constructor or field initialiser. Add your component's name to `componentFilter` too, or it will not be loaded.

Run the unit tests, which need Chrome, with `npm test`. Four of the eight tests currently fail: three do not supply inputs their components require, and one looks for a page title the app no longer has.

## License

Released under the [MIT License](LICENSE).

# Nuclear Toolbox — Android App Development Workshop

<img width="920" height="641" alt="app_cap" src="https://github.com/user-attachments/assets/dc87e03c-c10d-4d8e-8e67-9a0ace672380" />

In this workshop, you will **set up a Flutter development environment, run an Android app on your phone, and make simple changes to its code**.

You can use a **MacBook or Windows laptop**. You will also need an **Android phone and a USB data cable**.

The workshop app includes three features:

- **TOF Calculator** — Calculates neutron time of flight (TOF)
- **Nuclear Data Viewer** — Displays and plots EXFOR and evaluated nuclear data
- **Energy Loss Calculator** — Calculates particle energy loss

**Workshop goal:** Install the required software → Create an empty Flutter project → Add the provided source code → Run the app on an Android phone.

Creating or distributing a release APK is **not** part of this workshop.

---

## 1. What You Need

- A **MacBook or Windows laptop**
- An **Android phone**
- A **USB data cable** (not a charging-only cable)
- An internet connection

## 2. Install the Required Software

You will need **Git, Visual Studio Code (VS Code), Flutter SDK, and Android Studio**. If you already have any of these installed, skip that step.

### 2-1. Install Git

**Windows**

1. Download Git from [Git for Windows](https://git-scm.com/downloads/win).
2. Run the installer and keep the default options.

**Mac**

1. Open **Terminal** and type:

   ```bash
   git --version
   ```

2. If a Git version number appears, Git is already installed. **No further action is needed.**
3. If macOS asks you to install the **Command Line Tools**, select **Install** and follow the prompts.
4. If no installation prompt appears and Git is unavailable, run:

   ```bash
   xcode-select --install
   ```

   Then click **Install** in the macOS dialog. (This installs Git through Apple's Command Line Tools; **you do not need to install the full Xcode app**.)

### 2-2. Install VS Code and Flutter (Mac / Windows)

1. Download and install [Visual Studio Code](https://code.visualstudio.com/) for your operating system.
2. Open VS Code and select **Extensions** from the left sidebar.
3. Search for **Flutter** and install the **Flutter** extension. (The Dart extension is installed automatically.)
4. Open the **Command Palette**:
   - **Mac:** `Cmd + Shift + P`
   - **Windows:** `Ctrl + Shift + P`
5. Type and select **Flutter: New Project**.
6. If VS Code asks for the Flutter SDK location, click **Download SDK**.
7. Choose a folder for the Flutter SDK and click **Clone Flutter**.
8. When the download finishes, click **Add SDK to PATH**. (VS Code handles the PATH setup; **you do not need to edit environment variables manually**.)
9. Close and reopen VS Code and its terminal.

You do **not** need to create a project in this step. We will create the workshop project in Section 4.

> If Flutter is already installed, you do not need to download it again.

### 2-3. Install Android Studio (Mac / Windows)

1. Download and install [Android Studio](https://developer.android.com/studio) for your operating system.
2. Follow the installation wizard using the recommended default settings.
3. **Uncheck Android Virtual Device (AVD)** if it appears as an optional component. (We will use a real Android phone, so an emulator is unnecessary. If there is no AVD checkbox, simply continue.)
4. Open Android Studio once and follow the prompts to install the **Android SDK** and required tools.

> We will edit the app in **VS Code**. Android Studio is mainly needed to install the Android SDK and build tools.

## 3. Prepare Your Android Phone

1. Open **Settings → About phone** and find **Build number**.
2. Tap **Build number seven times** to enable **Developer options**. (On Samsung phones, go to **Settings → About phone → Software information → Build number**.)
3. Return to **Settings**, open **Developer options**, and enable **USB debugging**.
4. Connect your phone to your laptop using a USB data cable.
5. If your phone asks **Allow USB debugging?**, tap **Allow**.

> Menu names may vary by phone brand and Android version. On Windows, some phones may also require a manufacturer USB driver if they are not detected.

## 4. Create an Empty Flutter Project

1. Create a new **empty folder** on your laptop named **`nuclear_toolbox_workshop`**.
2. In VS Code, select **File → Open Folder** and open that folder.
3. Select **Terminal → New Terminal**.
4. Enter this command:

   ```bash
   flutter create --platforms=android .
   ```

**Include the final period (`.`).** It tells Flutter to create the project in the current folder.

After the command completes, the folder will contain `android/`, `lib/`, `pubspec.yaml`, and other project files.

## 5. Add the Workshop Source Code

1. Download the **workshop source ZIP** from this GitHub repository.
2. Extract the ZIP file.
3. Find these two items in the extracted files:
   - The **`lib/`** folder
   - The **`pubspec.yaml`** file
4. In your `nuclear_toolbox_workshop` project, **delete the existing `lib/` folder**.
5. Copy the extracted **`lib/` folder** into the project.
6. Copy the extracted **`pubspec.yaml`** into the project, **replacing the existing file**.

Your project should now look like this:

```text
nuclear_toolbox_workshop/
├── android/              # Created by flutter create
├── lib/                  # From the workshop ZIP
├── pubspec.yaml          # From the workshop ZIP
├── analysis_options.yaml
└── ...
```

> **Do not replace `android/`.** For this workshop, you only need `lib/` and `pubspec.yaml` from the ZIP.

## 6. Install the Required Packages

In the VS Code terminal, enter:

```bash
flutter pub get
```

Flutter will automatically download or locate the packages listed in `pubspec.yaml`. You do **not** need to install each package separately.

## 7. Run the App on Your Android Phone

With your phone connected by USB, enter these commands in the VS Code terminal.

**Step 1 — Check that your phone is detected:**

```bash
flutter devices
```

Make sure your Android phone appears in the device list.

**Step 2 — Run the app:**

```bash
flutter run
```

The first build may take longer because Flutter might need to download Android build tools. Once it completes, the **Nuclear Toolbox** app should open on your phone.

## 8. Modify the Code and Use Hot Reload

1. In VS Code, open a Dart file inside `lib/`.
2. Follow the instructor's directions to change some text or a calculation, then save the file.
3. While `flutter run` is active, press **`r`** in the terminal to apply **Hot Reload**.

To stop the app, press **`q`** in the terminal.

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| `git` is not found on Mac | Run `xcode-select --install` and follow the installation dialog. |
| `flutter` command is not found | Restart VS Code and the terminal. Check whether you clicked **Add SDK to PATH** during Flutter installation. |
| Android SDK error | Open Android Studio and check **SDK Manager**. |
| Android licenses need acceptance | Run `flutter doctor --android-licenses` and follow the prompts. |
| `flutter devices` does not show your phone | Check USB debugging, the permission popup on your phone, and the USB data cable. |
| Phone not detected on Windows | Install the phone manufacturer's USB driver if required. |
| Package-related error | Run `flutter pub get` again from the project folder. |
| More than one device is listed | Select your Android phone when running `flutter run`. |

## Official Links

- [Flutter installation using VS Code](https://docs.flutter.dev/install/with-vs-code)
- [Flutter Android development setup](https://docs.flutter.dev/platform-integration/android/setup)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Android Studio](https://developer.android.com/studio)
- [Git](https://git-scm.com/)

---

**Workshop:** Nuclear Toolbox — Android App Development with Flutter  
**Target platform:** Android (physical device)  
**Development OS:** macOS / Windows

## Nuclear Data Sources and Acknowledgements

This software was developed for non-commercial research and educational purposes.

The Nuclear Data Viewer utilizes experimental and evaluated nuclear reaction data from publicly available nuclear data libraries.

### 1. EXFOR (IAEA Nuclear Data Services)

Experimental nuclear reaction data are provided by the EXFOR database, maintained by the International Network of Nuclear Reaction Data Centres (NRDC) under the auspices of the International Atomic Energy Agency (IAEA).

- Website: https://www-nds.iaea.org/exfor/
- Reference: N. Otuka et al., "Towards a More Complete and Accurate Experimental Nuclear Reaction Data Library (EXFOR)," *Nuclear Data Sheets* **120**, 272–276 (2014).
- DOI: https://doi.org/10.1016/j.nds.2014.07.065

### 2. TENDL (TALYS-based Evaluated Nuclear Data Library)

Evaluated nuclear reaction data are obtained from the TENDL library, developed using the TALYS nuclear model code system.

- Website: https://tendl.imperial.ac.uk/
- Reference: A.J. Koning et al., "TENDL: Complete Nuclear Data Library for Innovative Nuclear Science and Technology," *Nuclear Data Sheets* **155**, 1–55 (2019).
- DOI: https://doi.org/10.1016/j.nds.2019.01.002

### Disclaimer

This is an independently developed software project.

Users should verify the accuracy and applicability of nuclear data and calculation results before using them for scientific research.

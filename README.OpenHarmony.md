<p align="center">
  <h1 align="center"> <code>flutter_quill</code> </h1>
</p>

This document describes the OpenHarmony adaptation for [Flutter Quill](https://pub.dev/packages/flutter_quill).

## 1. Installation and Usage

### 1.1 Installation

Go to the project directory and add the following dependencies in pubspec.yaml:

<!-- tabs:start -->

#### pubspec.yaml

```yaml
...

dependencies:
  flutter_quill:  
    git:
      url: https://gitcode.com/CPF-Flutter/fluttertpc_flutter_quill.git
      ref: TAG # Select the TAG according to the framework version below
      #ref: 11.4.1-ohos.1.0.0
...
```

### TAG Version Correspondence Table
| Flutter Framework Version | TAG                     | Branch |
|---------------------------|-------------------------|--------|
| 3.27                      | 11.4.1-ohos.1.0.0       | master |
| 3.35                      | 11.4.1-ohos.1.0.0       | master |

Execute Command

```bash
flutter pub get
```

<!-- tabs:end -->

### 1.2 Usage

For use cases see [example](example/lib/main.dart).

## 2. Constraints

### 2.1 Compatibility

This document is verified based on the following versions:

1. Flutter: 3.27.5-ohos-0.0.1; SDK: 5.0.0(12); IDE: DevEco Studio: 5.1.0.828; ROM: 5.1.0.130 SP8;
2. Flutter: 3.35.8-ohos-0.0.1; SDK: 6.0.1(21); IDE: DevEco Studio: 6.0.1.260; ROM: 6.0.0.120 SP6;

### 2.2 Permission Requirements

#### 2.2.1 Add permissions to the module.json5 file in the entry directory

>[Tips] [Reference for Permission Application](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing#section297715173233)

Open  `entry/src/main/module.json5` and add the following information:

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.READ_PASTEBOARD"
+  },
+  {
+    "name": "ohos.permission.WRITE_MEDIA"
+  }
]
```


## 3. API

> [!TIP] If the value of **ohos Support** is **yes**, it means that the ohos platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage is consistent across platforms.

### Flutter Quill API  
| Name               | Description                                  | Type    | Input                                                   | Output       | ohos Support |
|--------------------|----------------------------------------------|---------|---------------------------------------------------------|--------------|--------------|
| QuillEditor        | Rich text editor widget                       | class   | QuillController, ScrollController, FocusNode, etc.      | Widget       | yes          |
| QuillSimpleToolbar | Simple toolbar widget                         | class   | QuillController, configuration (buttons, styles, etc.)  | Widget       | yes          |
| QuillController    | Document controller (editing state and Delta management) | class   | Document, Selection, history configuration, etc., depends on quill_native_bridge, refer to readme [[README.OpenHarmony]](https://gitcode.com/openharmony-sig/fluttertpc_quill_native_bridge/blob/master/README.OpenHarmony.md) | Controller   | yes          |

---

## 4. Known Issues

## 5. Others

## 6. License

This project is licensed under [MIT License](./LICENSE).
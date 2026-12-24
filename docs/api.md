
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default system audio playback device ID.
+ value AUDIO_DEVICE_DEFAULT_PLAYBACK (0xffffffff)
// Default system audio recording device ID.
+ value AUDIO_DEVICE_DEFAULT_RECORDING (0xfffffffe)
// 32-bit native-endian IEEE float audio sample format.
+ value AUDIO_F32 (0x8120)
// Signed 16-bit native-endian PCM audio sample format.
+ value AUDIO_S16 (0x8010)
// Signed 32-bit native-endian PCM audio sample format.
+ value AUDIO_S32 (0x8020)
// Signed 8-bit PCM audio sample format.
+ value AUDIO_S8 (0x8008)
// Unsigned 8-bit PCM audio sample format.
+ value AUDIO_U8 (0x0008)
// Additive blending: `dstRGB = (srcRGB * srcA) + dstRGB`.
+ value BLENDMODE_ADD (0x00000002)
// Alpha blending: `dstRGB = (srcRGB * srcA) + (dstRGB * (1 - srcA))`.
+ value BLENDMODE_BLEND (0x00000001)
// Premultiplied alpha blending.
+ value BLENDMODE_BLEND_PREMULTIPLIED (0x00000010)
// Color modulate: `dstRGB = srcRGB * dstRGB`.
+ value BLENDMODE_MOD (0x00000004)
// Color multiply: `dstRGB = (srcRGB * dstRGB) + (dstRGB * (1 - srcA))`.
+ value BLENDMODE_MUL (0x00000008)
// No blending: `dstRGBA = srcRGBA`.
+ value BLENDMODE_NONE (0x00000000)
// Left mouse button index.
+ value BUTTON_LEFT (1)
// Bitmask for `BUTTON_LEFT` in mouse state bitfields.
+ value BUTTON_LMASK (1)
// Middle mouse button index.
+ value BUTTON_MIDDLE (2)
// Bitmask for `BUTTON_MIDDLE` in mouse state bitfields.
+ value BUTTON_MMASK (2)
// Right mouse button index.
+ value BUTTON_RIGHT (3)
// Bitmask for `BUTTON_RIGHT` in mouse state bitfields.
+ value BUTTON_RMASK (4)
// Extra mouse button 1 (typically "Back").
+ value BUTTON_X1 (4)
// Bitmask for `BUTTON_X1` in mouse state bitfields.
+ value BUTTON_X1MASK (8)
// Extra mouse button 2 (typically "Forward").
+ value BUTTON_X2 (5)
// Bitmask for `BUTTON_X2` in mouse state bitfields.
+ value BUTTON_X2MASK (16)
// Audio device added (`AudioDeviceEvent`).
+ value EVENT_AUDIO_DEVICE_ADDED (0x1100)
// Audio device format changed (`AudioDeviceEvent`).
+ value EVENT_AUDIO_DEVICE_FORMAT_CHANGED (0x1102)
// Audio device removed (`AudioDeviceEvent`).
+ value EVENT_AUDIO_DEVICE_REMOVED (0x1101)
// Camera device connected (`CameraDeviceEvent`).
+ value EVENT_CAMERA_DEVICE_ADDED (0x1400)
// Camera permission approved (`CameraDeviceEvent`).
+ value EVENT_CAMERA_DEVICE_APPROVED (0x1402)
// Camera permission denied (`CameraDeviceEvent`).
+ value EVENT_CAMERA_DEVICE_DENIED (0x1403)
// Camera device disconnected (`CameraDeviceEvent`).
+ value EVENT_CAMERA_DEVICE_REMOVED (0x1401)
// Clipboard contents changed.
+ value EVENT_CLIPBOARD_UPDATE (0x900)
// The application entered the background.
+ value EVENT_DID_ENTER_BACKGROUND (0x104)
// The application entered the foreground.
+ value EVENT_DID_ENTER_FOREGROUND (0x106)
// Display was connected (`DisplayEvent`).
+ value EVENT_DISPLAY_ADDED (0x152)
// Display content scale changed (`DisplayEvent`).
+ value EVENT_DISPLAY_CONTENT_SCALE_CHANGED (0x157)
// Display current mode changed (`DisplayEvent`).
+ value EVENT_DISPLAY_CURRENT_MODE_CHANGED (0x156)
// Display desktop mode changed (`DisplayEvent`).
+ value EVENT_DISPLAY_DESKTOP_MODE_CHANGED (0x155)
// Display position changed (`DisplayEvent`).
+ value EVENT_DISPLAY_MOVED (0x154)
// Display orientation changed (`DisplayEvent`).
+ value EVENT_DISPLAY_ORIENTATION (0x151)
// Display was disconnected (`DisplayEvent`).
+ value EVENT_DISPLAY_REMOVED (0x153)
// Display usable bounds changed (`DisplayEvent`).
+ value EVENT_DISPLAY_USABLE_BOUNDS_CHANGED (0x158)
// Drag-and-drop sequence started (`DropEvent`).
+ value EVENT_DROP_BEGIN (0x1002)
// Drag-and-drop sequence completed (`DropEvent`).
+ value EVENT_DROP_COMPLETE (0x1003)
// Drag-and-drop file path (`DropEvent`).
+ value EVENT_DROP_FILE (0x1000)
// Drag-and-drop cursor position update (`DropEvent`).
+ value EVENT_DROP_POSITION (0x1004)
// Drag-and-drop plain text (`DropEvent`).
+ value EVENT_DROP_TEXT (0x1001)
// Touch finger gesture canceled (`TouchFingerEvent`).
+ value EVENT_FINGER_CANCELED (0x703)
// Touch finger pressed (`TouchFingerEvent`).
+ value EVENT_FINGER_DOWN (0x700)
// Touch finger moved (`TouchFingerEvent`).
+ value EVENT_FINGER_MOTION (0x702)
// Touch finger lifted (`TouchFingerEvent`).
+ value EVENT_FINGER_UP (0x701)
// Gamepad connected (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_ADDED (0x653)
// Gamepad axis moved (`GamepadAxisEvent`).
+ value EVENT_GAMEPAD_AXIS_MOTION (0x650)
// Gamepad button pressed (`GamepadButtonEvent`).
+ value EVENT_GAMEPAD_BUTTON_DOWN (0x651)
// Gamepad button released (`GamepadButtonEvent`).
+ value EVENT_GAMEPAD_BUTTON_UP (0x652)
// Gamepad mapping updated (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_REMAPPED (0x655)
// Gamepad disconnected (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_REMOVED (0x654)
// Gamepad sensor updated (`GamepadSensorEvent`).
+ value EVENT_GAMEPAD_SENSOR_UPDATE (0x659)
// Gamepad Steam handle updated (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_STEAM_HANDLE_UPDATED (0x65b)
// Gamepad touchpad finger touched (`GamepadTouchpadEvent`).
+ value EVENT_GAMEPAD_TOUCHPAD_DOWN (0x656)
// Gamepad touchpad finger moved (`GamepadTouchpadEvent`).
+ value EVENT_GAMEPAD_TOUCHPAD_MOTION (0x657)
// Gamepad touchpad finger lifted (`GamepadTouchpadEvent`).
+ value EVENT_GAMEPAD_TOUCHPAD_UP (0x658)
// Gamepad state update completed (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_UPDATE_COMPLETE (0x65a)
// Joystick connected (`JoyDeviceEvent`).
+ value EVENT_JOYSTICK_ADDED (0x605)
// Joystick axis motion (`JoyAxisEvent`).
+ value EVENT_JOYSTICK_AXIS_MOTION (0x600)
// Joystick trackball motion (`JoyBallEvent`).
+ value EVENT_JOYSTICK_BALL_MOTION (0x601)
// Joystick battery state updated (`JoyBatteryEvent`).
+ value EVENT_JOYSTICK_BATTERY_UPDATED (0x607)
// Joystick button pressed (`JoyButtonEvent`).
+ value EVENT_JOYSTICK_BUTTON_DOWN (0x603)
// Joystick button released (`JoyButtonEvent`).
+ value EVENT_JOYSTICK_BUTTON_UP (0x604)
// Joystick hat position change (`JoyHatEvent`).
+ value EVENT_JOYSTICK_HAT_MOTION (0x602)
// Joystick disconnected (`JoyDeviceEvent`).
+ value EVENT_JOYSTICK_REMOVED (0x606)
// Joystick state update completed (`JoyDeviceEvent`).
+ value EVENT_JOYSTICK_UPDATE_COMPLETE (0x608)
// Keyboard device connected (`KeyboardDeviceEvent`).
+ value EVENT_KEYBOARD_ADDED (0x305)
// Keyboard device disconnected (`KeyboardDeviceEvent`).
+ value EVENT_KEYBOARD_REMOVED (0x306)
// Key pressed (`KeyboardEvent`).
+ value EVENT_KEY_DOWN (0x300)
// Key released (`KeyboardEvent`).
+ value EVENT_KEY_UP (0x301)
// Upper bound (exclusive) for user-defined event types.
+ value EVENT_LAST (0xffff)
// The user's locale preferences changed.
+ value EVENT_LOCALE_CHANGED (0x107)
// The application is low on memory.
+ value EVENT_LOW_MEMORY (0x102)
// Mouse device connected (`MouseDeviceEvent`).
+ value EVENT_MOUSE_ADDED (0x404)
// Mouse button pressed (`MouseButtonEvent`).
+ value EVENT_MOUSE_BUTTON_DOWN (0x401)
// Mouse button released (`MouseButtonEvent`).
+ value EVENT_MOUSE_BUTTON_UP (0x402)
// Mouse moved (`MouseMotionEvent`).
+ value EVENT_MOUSE_MOTION (0x400)
// Mouse device disconnected (`MouseDeviceEvent`).
+ value EVENT_MOUSE_REMOVED (0x405)
// Mouse wheel scrolled (`MouseWheelEvent`).
+ value EVENT_MOUSE_WHEEL (0x403)
// User-requested application quit.
+ value EVENT_QUIT (0x100)
// 2D render device was lost.
+ value EVENT_RENDER_DEVICE_LOST (0x2002)
// 2D render device was reset and textures must be recreated.
+ value EVENT_RENDER_DEVICE_RESET (0x2001)
// 2D render targets were reset and must be redrawn.
+ value EVENT_RENDER_TARGETS_RESET (0x2000)
// Sensor reading updated (`SensorEvent`).
+ value EVENT_SENSOR_UPDATE (0x1200)
// The OS color scheme (light/dark theme) changed.
+ value EVENT_SYSTEM_THEME_CHANGED (0x108)
// The application is being terminated by the OS.
+ value EVENT_TERMINATING (0x101)
// IME text composition update (`TextEditingEvent`).
+ value EVENT_TEXT_EDITING (0x302)
// IME candidate list updated.
+ value EVENT_TEXT_EDITING_CANDIDATES (0x307)
// UTF-8 text input (`TextInputEvent`).
+ value EVENT_TEXT_INPUT (0x303)
// First event type reserved for user-defined events registered via `register_events()`.
+ value EVENT_USER (0x8000)
// The application is about to enter the background.
+ value EVENT_WILL_ENTER_BACKGROUND (0x103)
// The application is about to enter the foreground.
+ value EVENT_WILL_ENTER_FOREGROUND (0x105)
// Window manager requested that the window close.
+ value EVENT_WINDOW_CLOSE_REQUESTED (0x210)
// Window has been destroyed.
+ value EVENT_WINDOW_DESTROYED (0x219)
// Window moved to display `data1`.
+ value EVENT_WINDOW_DISPLAY_CHANGED (0x213)
// Window display scale changed.
+ value EVENT_WINDOW_DISPLAY_SCALE_CHANGED (0x214)
// Window entered fullscreen mode.
+ value EVENT_WINDOW_ENTER_FULLSCREEN (0x217)
// Window should be redrawn.
+ value EVENT_WINDOW_EXPOSED (0x204)
// Window gained keyboard focus.
+ value EVENT_WINDOW_FOCUS_GAINED (0x20e)
// Window lost keyboard focus.
+ value EVENT_WINDOW_FOCUS_LOST (0x20f)
// Window HDR properties changed.
+ value EVENT_WINDOW_HDR_STATE_CHANGED (0x21a)
// Window has been hidden.
+ value EVENT_WINDOW_HIDDEN (0x203)
// Window left fullscreen mode.
+ value EVENT_WINDOW_LEAVE_FULLSCREEN (0x218)
// Window has been maximized.
+ value EVENT_WINDOW_MAXIMIZED (0x20a)
// Window has been minimized.
+ value EVENT_WINDOW_MINIMIZED (0x209)
// Mouse entered the window.
+ value EVENT_WINDOW_MOUSE_ENTER (0x20c)
// Mouse left the window.
+ value EVENT_WINDOW_MOUSE_LEAVE (0x20d)
// Window moved to `(data1, data2)` in screen coordinates.
+ value EVENT_WINDOW_MOVED (0x205)
// Window became occluded.
+ value EVENT_WINDOW_OCCLUDED (0x216)
// Window pixel size changed to `(data1, data2)` in physical pixels.
+ value EVENT_WINDOW_PIXEL_SIZE_CHANGED (0x207)
// Window resized to `(data1, data2)` in logical screen coordinates.
+ value EVENT_WINDOW_RESIZED (0x206)
// Window has been restored.
+ value EVENT_WINDOW_RESTORED (0x20b)
// Window safe area changed.
+ value EVENT_WINDOW_SAFE_AREA_CHANGED (0x215)
// Window has been shown.
+ value EVENT_WINDOW_SHOWN (0x202)
+ value GPU_BLENDFACTOR_CONSTANT_COLOR (11)
+ value GPU_BLENDFACTOR_DST_ALPHA (9)
+ value GPU_BLENDFACTOR_DST_COLOR (5)
+ value GPU_BLENDFACTOR_INVALID (0)
+ value GPU_BLENDFACTOR_ONE (2)
+ value GPU_BLENDFACTOR_ONE_MINUS_CONSTANT_COLOR (12)
+ value GPU_BLENDFACTOR_ONE_MINUS_DST_ALPHA (10)
+ value GPU_BLENDFACTOR_ONE_MINUS_DST_COLOR (6)
+ value GPU_BLENDFACTOR_ONE_MINUS_SRC_ALPHA (8)
+ value GPU_BLENDFACTOR_ONE_MINUS_SRC_COLOR (4)
+ value GPU_BLENDFACTOR_SRC_ALPHA (7)
+ value GPU_BLENDFACTOR_SRC_ALPHA_SATURATE (13)
+ value GPU_BLENDFACTOR_SRC_COLOR (3)
+ value GPU_BLENDFACTOR_ZERO (1)
+ value GPU_BLENDOP_ADD (1)
+ value GPU_BLENDOP_INVALID (0)
+ value GPU_BLENDOP_MAX (5)
+ value GPU_BLENDOP_MIN (4)
+ value GPU_BLENDOP_REVERSE_SUBTRACT (3)
+ value GPU_BLENDOP_SUBTRACT (2)
+ value GPU_BUFFERUSAGE_COMPUTE_STORAGE_READ (1 << 4)
+ value GPU_BUFFERUSAGE_COMPUTE_STORAGE_WRITE (1 << 5)
+ value GPU_BUFFERUSAGE_GRAPHICS_STORAGE_READ (1 << 3)
+ value GPU_BUFFERUSAGE_INDEX (1 << 1)
+ value GPU_BUFFERUSAGE_INDIRECT (1 << 2)
+ value GPU_BUFFERUSAGE_VERTEX (1 << 0)
+ value GPU_COLORCOMPONENT_A (1 << 3)
+ value GPU_COLORCOMPONENT_ALL (0xF)
+ value GPU_COLORCOMPONENT_B (1 << 2)
+ value GPU_COLORCOMPONENT_G (1 << 1)
+ value GPU_COLORCOMPONENT_R (1 << 0)
+ value GPU_COMPAREOP_ALWAYS (8)
+ value GPU_COMPAREOP_EQUAL (3)
+ value GPU_COMPAREOP_GREATER (5)
+ value GPU_COMPAREOP_GREATER_OR_EQUAL (7)
+ value GPU_COMPAREOP_INVALID (0)
+ value GPU_COMPAREOP_LESS (2)
+ value GPU_COMPAREOP_LESS_OR_EQUAL (4)
+ value GPU_COMPAREOP_NEVER (1)
+ value GPU_COMPAREOP_NOT_EQUAL (6)
+ value GPU_CUBEMAPFACE_NEGATIVEX (1)
+ value GPU_CUBEMAPFACE_NEGATIVEY (3)
+ value GPU_CUBEMAPFACE_NEGATIVEZ (5)
+ value GPU_CUBEMAPFACE_POSITIVEX (0)
+ value GPU_CUBEMAPFACE_POSITIVEY (2)
+ value GPU_CUBEMAPFACE_POSITIVEZ (4)
+ value GPU_CULLMODE_BACK (2)
+ value GPU_CULLMODE_FRONT (1)
+ value GPU_CULLMODE_NONE (0)
+ value GPU_FILLMODE_FILL (0)
+ value GPU_FILLMODE_LINE (1)
+ value GPU_FILTER_LINEAR (1)
+ value GPU_FILTER_NEAREST (0)
+ value GPU_FRONTFACE_CLOCKWISE (1)
+ value GPU_FRONTFACE_COUNTER_CLOCKWISE (0)
+ value GPU_INDEXELEMENTSIZE_16BIT (0)
+ value GPU_INDEXELEMENTSIZE_32BIT (1)
+ value GPU_LOADOP_CLEAR (1)
+ value GPU_LOADOP_DONT_CARE (2)
+ value GPU_LOADOP_LOAD (0)
+ value GPU_PRESENTMODE_IMMEDIATE (1)
+ value GPU_PRESENTMODE_MAILBOX (2)
+ value GPU_PRESENTMODE_VSYNC (0)
+ value GPU_PRIMITIVETYPE_LINELIST (2)
+ value GPU_PRIMITIVETYPE_LINESTRIP (3)
+ value GPU_PRIMITIVETYPE_POINTLIST (4)
+ value GPU_PRIMITIVETYPE_TRIANGLELIST (0)
+ value GPU_PRIMITIVETYPE_TRIANGLESTRIP (1)
+ value GPU_SAMPLECOUNT_1 (0)
+ value GPU_SAMPLECOUNT_2 (1)
+ value GPU_SAMPLECOUNT_4 (2)
+ value GPU_SAMPLECOUNT_8 (3)
+ value GPU_SAMPLERADDRESSMODE_CLAMP_TO_EDGE (2)
+ value GPU_SAMPLERADDRESSMODE_MIRRORED_REPEAT (1)
+ value GPU_SAMPLERADDRESSMODE_REPEAT (0)
+ value GPU_SAMPLERMIPMAPMODE_LINEAR (1)
+ value GPU_SAMPLERMIPMAPMODE_NEAREST (0)
+ value GPU_SHADERFORMAT_DXBC (1 << 2)
+ value GPU_SHADERFORMAT_DXIL (1 << 3)
+ value GPU_SHADERFORMAT_INVALID (0)
+ value GPU_SHADERFORMAT_METALLIB (1 << 5)
+ value GPU_SHADERFORMAT_MSL (1 << 4)
+ value GPU_SHADERFORMAT_PRIVATE (1 << 0)
+ value GPU_SHADERFORMAT_SPIRV (1 << 1)
+ value GPU_SHADERSTAGE_FRAGMENT (1)
+ value GPU_SHADERSTAGE_VERTEX (0)
+ value GPU_STENCILOP_DECREMENT_AND_CLAMP (5)
+ value GPU_STENCILOP_DECREMENT_AND_WRAP (8)
+ value GPU_STENCILOP_INCREMENT_AND_CLAMP (4)
+ value GPU_STENCILOP_INCREMENT_AND_WRAP (7)
+ value GPU_STENCILOP_INVALID (0)
+ value GPU_STENCILOP_INVERT (6)
+ value GPU_STENCILOP_KEEP (1)
+ value GPU_STENCILOP_REPLACE (3)
+ value GPU_STENCILOP_ZERO (2)
+ value GPU_STOREOP_DONT_CARE (1)
+ value GPU_STOREOP_RESOLVE (2)
+ value GPU_STOREOP_RESOLVE_AND_STORE (3)
+ value GPU_STOREOP_STORE (0)
+ value GPU_SWAPCHAINCOMPOSITION_HDR10_ST2084 (3)
+ value GPU_SWAPCHAINCOMPOSITION_HDR_EXTENDED_LINEAR (2)
+ value GPU_SWAPCHAINCOMPOSITION_SDR (0)
+ value GPU_SWAPCHAINCOMPOSITION_SDR_LINEAR (1)
+ value GPU_TEXTUREFORMAT_A8_UNORM (1)
+ value GPU_TEXTUREFORMAT_ASTC_10x10_FLOAT (102)
+ value GPU_TEXTUREFORMAT_ASTC_10x10_UNORM (74)
+ value GPU_TEXTUREFORMAT_ASTC_10x10_UNORM_SRGB (88)
+ value GPU_TEXTUREFORMAT_ASTC_10x5_FLOAT (99)
+ value GPU_TEXTUREFORMAT_ASTC_10x5_UNORM (71)
+ value GPU_TEXTUREFORMAT_ASTC_10x5_UNORM_SRGB (85)
+ value GPU_TEXTUREFORMAT_ASTC_10x6_FLOAT (100)
+ value GPU_TEXTUREFORMAT_ASTC_10x6_UNORM (72)
+ value GPU_TEXTUREFORMAT_ASTC_10x6_UNORM_SRGB (86)
+ value GPU_TEXTUREFORMAT_ASTC_10x8_FLOAT (101)
+ value GPU_TEXTUREFORMAT_ASTC_10x8_UNORM (73)
+ value GPU_TEXTUREFORMAT_ASTC_10x8_UNORM_SRGB (87)
+ value GPU_TEXTUREFORMAT_ASTC_12x10_FLOAT (103)
+ value GPU_TEXTUREFORMAT_ASTC_12x10_UNORM (75)
+ value GPU_TEXTUREFORMAT_ASTC_12x10_UNORM_SRGB (89)
+ value GPU_TEXTUREFORMAT_ASTC_12x12_FLOAT (104)
+ value GPU_TEXTUREFORMAT_ASTC_12x12_UNORM (76)
+ value GPU_TEXTUREFORMAT_ASTC_12x12_UNORM_SRGB (90)
+ value GPU_TEXTUREFORMAT_ASTC_4x4_FLOAT (91)
+ value GPU_TEXTUREFORMAT_ASTC_4x4_UNORM (63)
+ value GPU_TEXTUREFORMAT_ASTC_4x4_UNORM_SRGB (77)
+ value GPU_TEXTUREFORMAT_ASTC_5x4_FLOAT (92)
+ value GPU_TEXTUREFORMAT_ASTC_5x4_UNORM (64)
+ value GPU_TEXTUREFORMAT_ASTC_5x4_UNORM_SRGB (78)
+ value GPU_TEXTUREFORMAT_ASTC_5x5_FLOAT (93)
+ value GPU_TEXTUREFORMAT_ASTC_5x5_UNORM (65)
+ value GPU_TEXTUREFORMAT_ASTC_5x5_UNORM_SRGB (79)
+ value GPU_TEXTUREFORMAT_ASTC_6x5_FLOAT (94)
+ value GPU_TEXTUREFORMAT_ASTC_6x5_UNORM (66)
+ value GPU_TEXTUREFORMAT_ASTC_6x5_UNORM_SRGB (80)
+ value GPU_TEXTUREFORMAT_ASTC_6x6_FLOAT (95)
+ value GPU_TEXTUREFORMAT_ASTC_6x6_UNORM (67)
+ value GPU_TEXTUREFORMAT_ASTC_6x6_UNORM_SRGB (81)
+ value GPU_TEXTUREFORMAT_ASTC_8x5_FLOAT (96)
+ value GPU_TEXTUREFORMAT_ASTC_8x5_UNORM (68)
+ value GPU_TEXTUREFORMAT_ASTC_8x5_UNORM_SRGB (82)
+ value GPU_TEXTUREFORMAT_ASTC_8x6_FLOAT (97)
+ value GPU_TEXTUREFORMAT_ASTC_8x6_UNORM (69)
+ value GPU_TEXTUREFORMAT_ASTC_8x6_UNORM_SRGB (83)
+ value GPU_TEXTUREFORMAT_ASTC_8x8_FLOAT (98)
+ value GPU_TEXTUREFORMAT_ASTC_8x8_UNORM (70)
+ value GPU_TEXTUREFORMAT_ASTC_8x8_UNORM_SRGB (84)
+ value GPU_TEXTUREFORMAT_B4G4R4A4_UNORM (11)
+ value GPU_TEXTUREFORMAT_B5G5R5A1_UNORM (10)
+ value GPU_TEXTUREFORMAT_B5G6R5_UNORM (9)
+ value GPU_TEXTUREFORMAT_B8G8R8A8_UNORM (12)
+ value GPU_TEXTUREFORMAT_B8G8R8A8_UNORM_SRGB (53)
+ value GPU_TEXTUREFORMAT_BC1_RGBA_UNORM (13)
+ value GPU_TEXTUREFORMAT_BC1_RGBA_UNORM_SRGB (54)
+ value GPU_TEXTUREFORMAT_BC2_RGBA_UNORM (14)
+ value GPU_TEXTUREFORMAT_BC2_RGBA_UNORM_SRGB (55)
+ value GPU_TEXTUREFORMAT_BC3_RGBA_UNORM (15)
+ value GPU_TEXTUREFORMAT_BC3_RGBA_UNORM_SRGB (56)
+ value GPU_TEXTUREFORMAT_BC4_R_UNORM (16)
+ value GPU_TEXTUREFORMAT_BC5_RG_UNORM (17)
+ value GPU_TEXTUREFORMAT_BC6H_RGB_FLOAT (19)
+ value GPU_TEXTUREFORMAT_BC6H_RGB_UFLOAT (20)
+ value GPU_TEXTUREFORMAT_BC7_RGBA_UNORM (18)
+ value GPU_TEXTUREFORMAT_BC7_RGBA_UNORM_SRGB (57)
+ value GPU_TEXTUREFORMAT_D16_UNORM (58)
+ value GPU_TEXTUREFORMAT_D24_UNORM (59)
+ value GPU_TEXTUREFORMAT_D24_UNORM_S8_UINT (61)
+ value GPU_TEXTUREFORMAT_D32_FLOAT (60)
+ value GPU_TEXTUREFORMAT_D32_FLOAT_S8_UINT (62)
+ value GPU_TEXTUREFORMAT_INVALID (0)
+ value GPU_TEXTUREFORMAT_R10G10B10A2_UNORM (8)
+ value GPU_TEXTUREFORMAT_R11G11B10_UFLOAT (33)
+ value GPU_TEXTUREFORMAT_R16G16B16A16_FLOAT (29)
+ value GPU_TEXTUREFORMAT_R16G16B16A16_INT (48)
+ value GPU_TEXTUREFORMAT_R16G16B16A16_SNORM (26)
+ value GPU_TEXTUREFORMAT_R16G16B16A16_UINT (39)
+ value GPU_TEXTUREFORMAT_R16G16B16A16_UNORM (7)
+ value GPU_TEXTUREFORMAT_R16G16_FLOAT (28)
+ value GPU_TEXTUREFORMAT_R16G16_INT (47)
+ value GPU_TEXTUREFORMAT_R16G16_SNORM (25)
+ value GPU_TEXTUREFORMAT_R16G16_UINT (38)
+ value GPU_TEXTUREFORMAT_R16G16_UNORM (6)
+ value GPU_TEXTUREFORMAT_R16_FLOAT (27)
+ value GPU_TEXTUREFORMAT_R16_INT (46)
+ value GPU_TEXTUREFORMAT_R16_SNORM (24)
+ value GPU_TEXTUREFORMAT_R16_UINT (37)
+ value GPU_TEXTUREFORMAT_R16_UNORM (5)
+ value GPU_TEXTUREFORMAT_R32G32B32A32_FLOAT (32)
+ value GPU_TEXTUREFORMAT_R32G32B32A32_INT (51)
+ value GPU_TEXTUREFORMAT_R32G32B32A32_UINT (42)
+ value GPU_TEXTUREFORMAT_R32G32_FLOAT (31)
+ value GPU_TEXTUREFORMAT_R32G32_INT (50)
+ value GPU_TEXTUREFORMAT_R32G32_UINT (41)
+ value GPU_TEXTUREFORMAT_R32_FLOAT (30)
+ value GPU_TEXTUREFORMAT_R32_INT (49)
+ value GPU_TEXTUREFORMAT_R32_UINT (40)
+ value GPU_TEXTUREFORMAT_R8G8B8A8_INT (45)
+ value GPU_TEXTUREFORMAT_R8G8B8A8_SNORM (23)
+ value GPU_TEXTUREFORMAT_R8G8B8A8_UINT (36)
+ value GPU_TEXTUREFORMAT_R8G8B8A8_UNORM (4)
+ value GPU_TEXTUREFORMAT_R8G8B8A8_UNORM_SRGB (52)
+ value GPU_TEXTUREFORMAT_R8G8_INT (44)
+ value GPU_TEXTUREFORMAT_R8G8_SNORM (22)
+ value GPU_TEXTUREFORMAT_R8G8_UINT (35)
+ value GPU_TEXTUREFORMAT_R8G8_UNORM (3)
+ value GPU_TEXTUREFORMAT_R8_INT (43)
+ value GPU_TEXTUREFORMAT_R8_SNORM (21)
+ value GPU_TEXTUREFORMAT_R8_UINT (34)
+ value GPU_TEXTUREFORMAT_R8_UNORM (2)
+ value GPU_TEXTURETYPE_2D (0)
+ value GPU_TEXTURETYPE_2D_ARRAY (1)
+ value GPU_TEXTURETYPE_3D (2)
+ value GPU_TEXTURETYPE_CUBE (3)
+ value GPU_TEXTURETYPE_CUBE_ARRAY (4)
+ value GPU_TEXTUREUSAGE_COLOR_TARGET (1 << 1)
+ value GPU_TEXTUREUSAGE_COMPUTE_STORAGE_READ (1 << 4)
+ value GPU_TEXTUREUSAGE_COMPUTE_STORAGE_SIMULTANEOUS_READ_WRITE (1 << 6)
+ value GPU_TEXTUREUSAGE_COMPUTE_STORAGE_WRITE (1 << 5)
+ value GPU_TEXTUREUSAGE_DEPTH_STENCIL_TARGET (1 << 2)
+ value GPU_TEXTUREUSAGE_GRAPHICS_STORAGE_READ (1 << 3)
+ value GPU_TEXTUREUSAGE_SAMPLER (1 << 0)
+ value GPU_TRANSFERBUFFERUSAGE_DOWNLOAD (1)
+ value GPU_TRANSFERBUFFERUSAGE_UPLOAD (0)
+ value GPU_VERTEXELEMENTFORMAT_BYTE2 (13)
+ value GPU_VERTEXELEMENTFORMAT_BYTE2_NORM (17)
+ value GPU_VERTEXELEMENTFORMAT_BYTE4 (14)
+ value GPU_VERTEXELEMENTFORMAT_BYTE4_NORM (18)
+ value GPU_VERTEXELEMENTFORMAT_FLOAT (9)
+ value GPU_VERTEXELEMENTFORMAT_FLOAT2 (10)
+ value GPU_VERTEXELEMENTFORMAT_FLOAT3 (11)
+ value GPU_VERTEXELEMENTFORMAT_FLOAT4 (12)
+ value GPU_VERTEXELEMENTFORMAT_HALF2 (29)
+ value GPU_VERTEXELEMENTFORMAT_HALF4 (30)
+ value GPU_VERTEXELEMENTFORMAT_INT (1)
+ value GPU_VERTEXELEMENTFORMAT_INT2 (2)
+ value GPU_VERTEXELEMENTFORMAT_INT3 (3)
+ value GPU_VERTEXELEMENTFORMAT_INT4 (4)
+ value GPU_VERTEXELEMENTFORMAT_INVALID (0)
+ value GPU_VERTEXELEMENTFORMAT_SHORT2 (21)
+ value GPU_VERTEXELEMENTFORMAT_SHORT2_NORM (25)
+ value GPU_VERTEXELEMENTFORMAT_SHORT4 (22)
+ value GPU_VERTEXELEMENTFORMAT_SHORT4_NORM (26)
+ value GPU_VERTEXELEMENTFORMAT_UBYTE2 (15)
+ value GPU_VERTEXELEMENTFORMAT_UBYTE2_NORM (19)
+ value GPU_VERTEXELEMENTFORMAT_UBYTE4 (16)
+ value GPU_VERTEXELEMENTFORMAT_UBYTE4_NORM (20)
+ value GPU_VERTEXELEMENTFORMAT_UINT (5)
+ value GPU_VERTEXELEMENTFORMAT_UINT2 (6)
+ value GPU_VERTEXELEMENTFORMAT_UINT3 (7)
+ value GPU_VERTEXELEMENTFORMAT_UINT4 (8)
+ value GPU_VERTEXELEMENTFORMAT_USHORT2 (23)
+ value GPU_VERTEXELEMENTFORMAT_USHORT2_NORM (27)
+ value GPU_VERTEXELEMENTFORMAT_USHORT4 (24)
+ value GPU_VERTEXELEMENTFORMAT_USHORT4_NORM (28)
+ value GPU_VERTEXINPUTRATE_INSTANCE (1)
+ value GPU_VERTEXINPUTRATE_VERTEX (0)
// Joystick hat is centered.
+ value HAT_CENTERED (0x00)
// Joystick hat is down.
+ value HAT_DOWN (0x04)
// Joystick hat is left.
+ value HAT_LEFT (0x08)
// Joystick hat is down-left.
+ value HAT_LEFTDOWN (0x0c)
// Joystick hat is up-left.
+ value HAT_LEFTUP (0x09)
// Joystick hat is right.
+ value HAT_RIGHT (0x02)
// Joystick hat is down-right.
+ value HAT_RIGHTDOWN (0x06)
// Joystick hat is up-right.
+ value HAT_RIGHTUP (0x03)
// Joystick hat is up.
+ value HAT_UP (0x01)
// Hint specifying the reverse-DNS application identifier (e.g. `"com.example.app"`).
+ value HINT_APP_ID ("SDL_APP_ID")
// Hint specifying the human-readable application name.
+ value HINT_APP_NAME ("SDL_APP_NAME")
// Hint selecting the audio backend (e.g. `"dummy"`, `"pulseaudio"`, `"alsa"`).
+ value HINT_AUDIO_DRIVER ("SDL_AUDIO_DRIVER")
// Hint selecting the GPU driver (e.g. `"vulkan"`, `"metal"`, `"direct3d12"`).
+ value HINT_GPU_DRIVER ("SDL_GPU_DRIVER")
// Hint enabling background joystick/gamepad events when unfocused.
+ value HINT_JOYSTICK_ALLOW_BACKGROUND_EVENTS ("SDL_JOYSTICK_ALLOW_BACKGROUND_EVENTS")
// Hint selecting the 2D renderer backend (e.g. `"software"`, `"vulkan"`, `"opengl"`).
+ value HINT_RENDER_DRIVER ("SDL_RENDER_DRIVER")
// Hint setting default renderer vertical sync.
+ value HINT_RENDER_VSYNC ("SDL_RENDER_VSYNC")
// Hint controlling whether the screensaver is allowed while SDL video is active.
+ value HINT_VIDEO_ALLOW_SCREENSAVER ("SDL_VIDEO_ALLOW_SCREENSAVER")
// Hint selecting the video backend (e.g. `"dummy"`, `"wayland"`, `"x11"`).
+ value HINT_VIDEO_DRIVER ("SDL_VIDEO_DRIVER")
// Hint controlling whether fullscreen windows minimize on focus loss.
+ value HINT_VIDEO_MINIMIZE_ON_FOCUS_LOSS ("SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS")
// Hint setting Wayland libdecor usage.
+ value HINT_VIDEO_WAYLAND_ALLOW_LIBDECOR ("SDL_VIDEO_WAYLAND_ALLOW_LIBDECOR")
// Hint controlling X11 compositor bypass.
+ value HINT_VIDEO_X11_NET_WM_BYPASS_COMPOSITOR ("SDL_VIDEO_X11_NET_WM_BYPASS_COMPOSITOR")
// Audio subsystem initialization flag.
+ value INIT_AUDIO (0x00000010)
// Camera subsystem initialization flag.
+ value INIT_CAMERA (0x00010000)
// Events subsystem initialization flag.
+ value INIT_EVENTS (0x00004000)
// Gamepad subsystem initialization flag (implies joystick).
+ value INIT_GAMEPAD (0x00002000)
// Haptic (force feedback) subsystem initialization flag.
+ value INIT_HAPTIC (0x00001000)
// Joystick subsystem initialization flag (implies events).
+ value INIT_JOYSTICK (0x00000200)
// Sensor subsystem initialization flag.
+ value INIT_SENSOR (0x00008000)
// Video subsystem initialization flag (implies events).
+ value INIT_VIDEO (0x00000020)
// Either Alt key.
+ value KMOD_ALT (0x0300)
// Caps Lock active.
+ value KMOD_CAPS (0x2000)
// Either Control key.
+ value KMOD_CTRL (0x00c0)
// Either GUI key.
+ value KMOD_GUI (0x0c00)
// Left Alt modifier.
+ value KMOD_LALT (0x0100)
// Left Control modifier.
+ value KMOD_LCTRL (0x0040)
// Left GUI (Super/Command/Win) modifier.
+ value KMOD_LGUI (0x0400)
// Left Shift modifier.
+ value KMOD_LSHIFT (0x0001)
// AltGr / Mode modifier.
+ value KMOD_MODE (0x4000)
// No modifier keys pressed.
+ value KMOD_NONE (0x0000)
// Num Lock active.
+ value KMOD_NUM (0x1000)
// Right Alt modifier.
+ value KMOD_RALT (0x0200)
// Right Control modifier.
+ value KMOD_RCTRL (0x0080)
// Right GUI (Super/Command/Win) modifier.
+ value KMOD_RGUI (0x0800)
// Right Shift modifier.
+ value KMOD_RSHIFT (0x0002)
// Scroll Lock active.
+ value KMOD_SCROLL (0x8000)
// Either Shift key.
+ value KMOD_SHIFT (0x0003)
// Place buttons left to right.
+ value MESSAGEBOX_BUTTONS_LEFT_TO_RIGHT (0x00000080)
// Place buttons right to left.
+ value MESSAGEBOX_BUTTONS_RIGHT_TO_LEFT (0x00000100)
// Marks a button as the default Escape-key action in `show_message_box()`.
+ value MESSAGEBOX_BUTTON_ESCAPEKEY_DEFAULT (0x00000002)
// Marks a button as the default Return-key action in `show_message_box()`.
+ value MESSAGEBOX_BUTTON_RETURNKEY_DEFAULT (0x00000001)
// Error dialog icon.
+ value MESSAGEBOX_ERROR (0x00000010)
// Informational dialog icon.
+ value MESSAGEBOX_INFORMATION (0x00000040)
// Warning dialog icon.
+ value MESSAGEBOX_WARNING (0x00000020)
// Flipped ("natural") mouse wheel scroll direction; multiply `x`/`y` by `-1` to normalize.
+ value MOUSEWHEEL_FLIPPED (1)
// Normal mouse wheel scroll direction.
+ value MOUSEWHEEL_NORMAL (0)
// 32-bit ABGR pixel format in byte order `[A, B, G, R]` (little-endian alias of `PIXELFORMAT_RGBA8888`).
+ value PIXELFORMAT_ABGR32 (0x16462004)
// 32-bit ABGR8888 packed pixel format.
+ value PIXELFORMAT_ABGR8888 (0x16762004)
// 32-bit ARGB pixel format in byte order `[A, R, G, B]` (little-endian alias of `PIXELFORMAT_BGRA8888`).
+ value PIXELFORMAT_ARGB32 (0x16862004)
// 32-bit ARGB8888 packed pixel format.
+ value PIXELFORMAT_ARGB8888 (0x16362004)
// 24-bit BGR pixel format in byte order `[B, G, R]`.
+ value PIXELFORMAT_BGR24 (0x17401803)
// 32-bit BGRA pixel format in byte order `[B, G, R, A]` (little-endian alias of `PIXELFORMAT_ARGB8888`).
+ value PIXELFORMAT_BGRA32 (0x16362004)
// 32-bit BGRA8888 packed pixel format.
+ value PIXELFORMAT_BGRA8888 (0x16862004)
// 8-bit paletted indexed pixel format.
+ value PIXELFORMAT_INDEX8 (0x13000801)
// Planar mode: Y + U + V (3 planes).
+ value PIXELFORMAT_IYUV (0x56555949)
// Planar mode: Y + U/V interleaved (2 planes).
+ value PIXELFORMAT_NV12 (0x3231564e)
// Planar mode: Y + V/U interleaved (2 planes).
+ value PIXELFORMAT_NV21 (0x3132564e)
// 24-bit RGB pixel format in byte order `[R, G, B]`.
+ value PIXELFORMAT_RGB24 (0x17101803)
// 128-bit single-precision float RGBA pixel format.
+ value PIXELFORMAT_RGBA128_FLOAT (0x1b208010)
// 32-bit RGBA pixel format in byte order `[R, G, B, A]` (little-endian alias of `PIXELFORMAT_ABGR8888`).
+ value PIXELFORMAT_RGBA32 (0x16762004)
// 64-bit half-float RGBA pixel format.
+ value PIXELFORMAT_RGBA64_FLOAT (0x1a204008)
// 32-bit RGBA8888 packed pixel format.
+ value PIXELFORMAT_RGBA8888 (0x16462004)
// 32-bit XBGR8888 pixel format (8 bits unused + B, G, R).
+ value PIXELFORMAT_XBGR8888 (0x16561804)
// 32-bit XRGB8888 pixel format (8 bits unused + R, G, B).
+ value PIXELFORMAT_XRGB8888 (0x16161804)
// Planar mode: Y + V + U (3 planes).
+ value PIXELFORMAT_YV12 (0x32315659)
+ value PROP_GPU_DEVICE_CREATE_DEBUGMODE_BOOLEAN ("SDL.gpu.device.create.debugmode")
+ value PROP_GPU_DEVICE_CREATE_FEATURE_ANISOTROPY_BOOLEAN ("SDL.gpu.device.create.feature.anisotropy")
+ value PROP_GPU_DEVICE_CREATE_FEATURE_CLIP_DISTANCE_BOOLEAN ("SDL.gpu.device.create.feature.clip_distance")
+ value PROP_GPU_DEVICE_CREATE_FEATURE_DEPTH_CLAMPING_BOOLEAN ("SDL.gpu.device.create.feature.depth_clamping")
+ value PROP_GPU_DEVICE_CREATE_FEATURE_INDIRECT_DRAW_FIRST_INSTANCE_BOOLEAN ("SDL.gpu.device.create.feature.indirect_draw_first_instance")
+ value PROP_GPU_DEVICE_CREATE_NAME_STRING ("SDL.gpu.device.create.name")
+ value PROP_GPU_DEVICE_CREATE_PREFERLOWPOWER_BOOLEAN ("SDL.gpu.device.create.preferlowpower")
+ value PROP_GPU_DEVICE_CREATE_SHADERS_DXBC_BOOLEAN ("SDL.gpu.device.create.shaders.dxbc")
+ value PROP_GPU_DEVICE_CREATE_SHADERS_DXIL_BOOLEAN ("SDL.gpu.device.create.shaders.dxil")
+ value PROP_GPU_DEVICE_CREATE_SHADERS_METALLIB_BOOLEAN ("SDL.gpu.device.create.shaders.metallib")
+ value PROP_GPU_DEVICE_CREATE_SHADERS_MSL_BOOLEAN ("SDL.gpu.device.create.shaders.msl")
+ value PROP_GPU_DEVICE_CREATE_SHADERS_PRIVATE_BOOLEAN ("SDL.gpu.device.create.shaders.private")
+ value PROP_GPU_DEVICE_CREATE_SHADERS_SPIRV_BOOLEAN ("SDL.gpu.device.create.shaders.spirv")
+ value PROP_GPU_DEVICE_CREATE_VERBOSE_BOOLEAN ("SDL.gpu.device.create.verbose")
// Enable adaptive vertical sync (fall back to immediate presentation on late frames).
+ value RENDERER_VSYNC_ADAPTIVE (-1)
// Disable vertical sync.
+ value RENDERER_VSYNC_DISABLED (0)
// Physical `0` key.
+ value SCANCODE_0 (39)
// Physical `1` key.
+ value SCANCODE_1 (30)
// Physical `2` key.
+ value SCANCODE_2 (31)
// Physical `3` key.
+ value SCANCODE_3 (32)
// Physical `4` key.
+ value SCANCODE_4 (33)
// Physical `5` key.
+ value SCANCODE_5 (34)
// Physical `6` key.
+ value SCANCODE_6 (35)
// Physical `7` key.
+ value SCANCODE_7 (36)
// Physical `8` key.
+ value SCANCODE_8 (37)
// Physical `9` key.
+ value SCANCODE_9 (38)
// Physical `A` key.
+ value SCANCODE_A (4)
// Physical Apostrophe key.
+ value SCANCODE_APOSTROPHE (52)
// Physical `B` key.
+ value SCANCODE_B (5)
// Physical Backslash key.
+ value SCANCODE_BACKSLASH (49)
// Physical Backspace key.
+ value SCANCODE_BACKSPACE (42)
// Physical `C` key.
+ value SCANCODE_C (6)
// Physical Caps Lock key.
+ value SCANCODE_CAPSLOCK (57)
// Physical Comma key.
+ value SCANCODE_COMMA (54)
// Total number of defined SDL3 scancodes (array length for keyboard state).
+ value SCANCODE_COUNT (512)
// Physical `D` key.
+ value SCANCODE_D (7)
// Physical Delete key.
+ value SCANCODE_DELETE (76)
// Physical Down Arrow key.
+ value SCANCODE_DOWN (81)
// Physical `E` key.
+ value SCANCODE_E (8)
// Physical End key.
+ value SCANCODE_END (77)
// Physical Equals key.
+ value SCANCODE_EQUALS (46)
// Physical Escape key.
+ value SCANCODE_ESCAPE (41)
// Physical `F` key.
+ value SCANCODE_F (9)
// Physical F1 key.
+ value SCANCODE_F1 (58)
// Physical F10 key.
+ value SCANCODE_F10 (67)
// Physical F11 key.
+ value SCANCODE_F11 (68)
// Physical F12 key.
+ value SCANCODE_F12 (69)
// Physical F2 key.
+ value SCANCODE_F2 (59)
// Physical F3 key.
+ value SCANCODE_F3 (60)
// Physical F4 key.
+ value SCANCODE_F4 (61)
// Physical F5 key.
+ value SCANCODE_F5 (62)
// Physical F6 key.
+ value SCANCODE_F6 (63)
// Physical F7 key.
+ value SCANCODE_F7 (64)
// Physical F8 key.
+ value SCANCODE_F8 (65)
// Physical F9 key.
+ value SCANCODE_F9 (66)
// Physical `G` key.
+ value SCANCODE_G (10)
// Physical Grave / Backtick key.
+ value SCANCODE_GRAVE (53)
// Physical `H` key.
+ value SCANCODE_H (11)
// Physical Home key.
+ value SCANCODE_HOME (74)
// Physical `I` key.
+ value SCANCODE_I (12)
// Physical Insert key.
+ value SCANCODE_INSERT (73)
// Physical `J` key.
+ value SCANCODE_J (13)
// Physical `K` key.
+ value SCANCODE_K (14)
// Physical Keypad `0` key.
+ value SCANCODE_KP_0 (98)
// Physical Keypad `1` key.
+ value SCANCODE_KP_1 (89)
// Physical Keypad `2` key.
+ value SCANCODE_KP_2 (90)
// Physical Keypad `3` key.
+ value SCANCODE_KP_3 (91)
// Physical Keypad `4` key.
+ value SCANCODE_KP_4 (92)
// Physical Keypad `5` key.
+ value SCANCODE_KP_5 (93)
// Physical Keypad `6` key.
+ value SCANCODE_KP_6 (94)
// Physical Keypad `7` key.
+ value SCANCODE_KP_7 (95)
// Physical Keypad `8` key.
+ value SCANCODE_KP_8 (96)
// Physical Keypad `9` key.
+ value SCANCODE_KP_9 (97)
// Physical Keypad `/` key.
+ value SCANCODE_KP_DIVIDE (84)
// Physical Keypad Enter key.
+ value SCANCODE_KP_ENTER (88)
// Physical Keypad `=` key.
+ value SCANCODE_KP_EQUALS (103)
// Physical Keypad `-` key.
+ value SCANCODE_KP_MINUS (86)
// Physical Keypad `*` key.
+ value SCANCODE_KP_MULTIPLY (85)
// Physical Keypad `.` key.
+ value SCANCODE_KP_PERIOD (99)
// Physical Keypad `+` key.
+ value SCANCODE_KP_PLUS (87)
// Physical `L` key.
+ value SCANCODE_L (15)
// Physical Left Alt key.
+ value SCANCODE_LALT (226)
// Physical Left Control key.
+ value SCANCODE_LCTRL (224)
// Physical Left Arrow key.
+ value SCANCODE_LEFT (80)
// Physical Left Bracket key.
+ value SCANCODE_LEFTBRACKET (47)
// Physical Left GUI key.
+ value SCANCODE_LGUI (227)
// Physical Left Shift key.
+ value SCANCODE_LSHIFT (225)
// Physical `M` key.
+ value SCANCODE_M (16)
// Physical Minus key.
+ value SCANCODE_MINUS (45)
// Physical `N` key.
+ value SCANCODE_N (17)
// Physical Num Lock / Clear key.
+ value SCANCODE_NUMLOCKCLEAR (83)
// Physical `O` key.
+ value SCANCODE_O (18)
// Physical `P` key.
+ value SCANCODE_P (19)
// Physical Page Down key.
+ value SCANCODE_PAGEDOWN (78)
// Physical Page Up key.
+ value SCANCODE_PAGEUP (75)
// Physical Pause key.
+ value SCANCODE_PAUSE (72)
// Physical Period key.
+ value SCANCODE_PERIOD (55)
// Physical Print Screen key.
+ value SCANCODE_PRINTSCREEN (70)
// Physical `Q` key.
+ value SCANCODE_Q (20)
// Physical `R` key.
+ value SCANCODE_R (21)
// Physical Right Alt key.
+ value SCANCODE_RALT (230)
// Physical Right Control key.
+ value SCANCODE_RCTRL (228)
// Physical Return / Enter key.
+ value SCANCODE_RETURN (40)
// Physical Right GUI key.
+ value SCANCODE_RGUI (231)
// Physical Right Arrow key.
+ value SCANCODE_RIGHT (79)
// Physical Right Bracket key.
+ value SCANCODE_RIGHTBRACKET (48)
// Physical Right Shift key.
+ value SCANCODE_RSHIFT (229)
// Physical `S` key.
+ value SCANCODE_S (22)
// Physical Scroll Lock key.
+ value SCANCODE_SCROLLLOCK (71)
// Physical Semicolon key.
+ value SCANCODE_SEMICOLON (51)
// Physical Slash key.
+ value SCANCODE_SLASH (56)
// Physical Spacebar key.
+ value SCANCODE_SPACE (44)
// Physical `T` key.
+ value SCANCODE_T (23)
// Physical Tab key.
+ value SCANCODE_TAB (43)
// Physical `U` key.
+ value SCANCODE_U (24)
// Unknown scancode.
+ value SCANCODE_UNKNOWN (0)
// Physical Up Arrow key.
+ value SCANCODE_UP (82)
// Physical `V` key.
+ value SCANCODE_V (25)
// Physical `W` key.
+ value SCANCODE_W (26)
// Physical `X` key.
+ value SCANCODE_X (27)
// Physical `Y` key.
+ value SCANCODE_Y (28)
// Physical `Z` key.
+ value SCANCODE_Z (29)
// Digit `0` key.
+ value SDLK_0 (0x30)
// Digit `1` key.
+ value SDLK_1 (0x31)
// Digit `2` key.
+ value SDLK_2 (0x32)
// Digit `3` key.
+ value SDLK_3 (0x33)
// Digit `4` key.
+ value SDLK_4 (0x34)
// Digit `5` key.
+ value SDLK_5 (0x35)
// Digit `6` key.
+ value SDLK_6 (0x36)
// Digit `7` key.
+ value SDLK_7 (0x37)
// Digit `8` key.
+ value SDLK_8 (0x38)
// Digit `9` key.
+ value SDLK_9 (0x39)
// Letter `A` key.
+ value SDLK_A (0x61)
// Apostrophe `'` key.
+ value SDLK_APOSTROPHE (0x27)
// Letter `B` key.
+ value SDLK_B (0x62)
// Backslash `\` key.
+ value SDLK_BACKSLASH (0x5c)
// Backspace key.
+ value SDLK_BACKSPACE (0x08)
// Letter `C` key.
+ value SDLK_C (0x63)
// Caps Lock key.
+ value SDLK_CAPSLOCK (0x40000039)
// Comma `,` key.
+ value SDLK_COMMA (0x2c)
// Letter `D` key.
+ value SDLK_D (0x64)
// Delete key.
+ value SDLK_DELETE (0x7f)
// Down arrow key.
+ value SDLK_DOWN (0x40000051)
// Letter `E` key.
+ value SDLK_E (0x65)
// End key.
+ value SDLK_END (0x4000004d)
// Equals `=` key.
+ value SDLK_EQUALS (0x3d)
// Escape key.
+ value SDLK_ESCAPE (0x1b)
// Letter `F` key.
+ value SDLK_F (0x66)
// Function key F1.
+ value SDLK_F1 (0x4000003a)
// Function key F10.
+ value SDLK_F10 (0x40000043)
// Function key F11.
+ value SDLK_F11 (0x40000044)
// Function key F12.
+ value SDLK_F12 (0x40000045)
// Function key F2.
+ value SDLK_F2 (0x4000003b)
// Function key F3.
+ value SDLK_F3 (0x4000003c)
// Function key F4.
+ value SDLK_F4 (0x4000003d)
// Function key F5.
+ value SDLK_F5 (0x4000003e)
// Function key F6.
+ value SDLK_F6 (0x4000003f)
// Function key F7.
+ value SDLK_F7 (0x40000040)
// Function key F8.
+ value SDLK_F8 (0x40000041)
// Function key F9.
+ value SDLK_F9 (0x40000042)
// Letter `G` key.
+ value SDLK_G (0x67)
// Grave / backtick `` ` `` key.
+ value SDLK_GRAVE (0x60)
// Letter `H` key.
+ value SDLK_H (0x68)
// Home key.
+ value SDLK_HOME (0x4000004a)
// Letter `I` key.
+ value SDLK_I (0x69)
// Insert key.
+ value SDLK_INSERT (0x40000049)
// Letter `J` key.
+ value SDLK_J (0x6a)
// Letter `K` key.
+ value SDLK_K (0x6b)
// Keypad `0` key.
+ value SDLK_KP_0 (0x40000062)
// Keypad `1` key.
+ value SDLK_KP_1 (0x40000059)
// Keypad `2` key.
+ value SDLK_KP_2 (0x4000005a)
// Keypad `3` key.
+ value SDLK_KP_3 (0x4000005b)
// Keypad `4` key.
+ value SDLK_KP_4 (0x4000005c)
// Keypad `5` key.
+ value SDLK_KP_5 (0x4000005d)
// Keypad `6` key.
+ value SDLK_KP_6 (0x4000005e)
// Keypad `7` key.
+ value SDLK_KP_7 (0x4000005f)
// Keypad `8` key.
+ value SDLK_KP_8 (0x40000060)
// Keypad `9` key.
+ value SDLK_KP_9 (0x40000061)
// Keypad `/` key.
+ value SDLK_KP_DIVIDE (0x40000054)
// Keypad Enter key.
+ value SDLK_KP_ENTER (0x40000058)
// Keypad `=` key.
+ value SDLK_KP_EQUALS (0x40000067)
// Keypad `-` key.
+ value SDLK_KP_MINUS (0x40000056)
// Keypad `*` key.
+ value SDLK_KP_MULTIPLY (0x40000055)
// Keypad `.` key.
+ value SDLK_KP_PERIOD (0x40000063)
// Keypad `+` key.
+ value SDLK_KP_PLUS (0x40000057)
// Letter `L` key.
+ value SDLK_L (0x6c)
// Left Alt key.
+ value SDLK_LALT (0x400000e2)
// Left Control key.
+ value SDLK_LCTRL (0x400000e0)
// Left arrow key.
+ value SDLK_LEFT (0x40000050)
// Left bracket `[` key.
+ value SDLK_LEFTBRACKET (0x5b)
// Left GUI (Super/Command/Win) key.
+ value SDLK_LGUI (0x400000e3)
// Left Shift key.
+ value SDLK_LSHIFT (0x400000e1)
// Letter `M` key.
+ value SDLK_M (0x6d)
// Minus `-` key.
+ value SDLK_MINUS (0x2d)
// Letter `N` key.
+ value SDLK_N (0x6e)
// Num Lock / Clear key.
+ value SDLK_NUMLOCKCLEAR (0x40000053)
// Letter `O` key.
+ value SDLK_O (0x6f)
// Letter `P` key.
+ value SDLK_P (0x70)
// Page Down key.
+ value SDLK_PAGEDOWN (0x4000004e)
// Page Up key.
+ value SDLK_PAGEUP (0x4000004b)
// Pause / Break key.
+ value SDLK_PAUSE (0x40000048)
// Period `.` key.
+ value SDLK_PERIOD (0x2e)
// Print Screen key.
+ value SDLK_PRINTSCREEN (0x40000046)
// Letter `Q` key.
+ value SDLK_Q (0x71)
// Letter `R` key.
+ value SDLK_R (0x72)
// Right Alt key.
+ value SDLK_RALT (0x400000e6)
// Right Control key.
+ value SDLK_RCTRL (0x400000e4)
// Return / Enter key.
+ value SDLK_RETURN (0x0d)
// Right GUI (Super/Command/Win) key.
+ value SDLK_RGUI (0x400000e7)
// Right arrow key.
+ value SDLK_RIGHT (0x4000004f)
// Right bracket `]` key.
+ value SDLK_RIGHTBRACKET (0x5d)
// Right Shift key.
+ value SDLK_RSHIFT (0x400000e5)
// Letter `S` key.
+ value SDLK_S (0x73)
// Scroll Lock key.
+ value SDLK_SCROLLLOCK (0x40000047)
// Semicolon `;` key.
+ value SDLK_SEMICOLON (0x3b)
// Slash `/` key.
+ value SDLK_SLASH (0x2f)
// Spacebar key.
+ value SDLK_SPACE (0x20)
// Letter `T` key.
+ value SDLK_T (0x74)
// Tab key.
+ value SDLK_TAB (0x09)
// Letter `U` key.
+ value SDLK_U (0x75)
// Unknown keycode.
+ value SDLK_UNKNOWN (0x00)
// Up arrow key.
+ value SDLK_UP (0x40000052)
// Letter `V` key.
+ value SDLK_V (0x76)
// Letter `W` key.
+ value SDLK_W (0x77)
// Letter `X` key.
+ value SDLK_X (0x78)
// Letter `Y` key.
+ value SDLK_Y (0x79)
// Letter `Z` key.
+ value SDLK_Z (0x7a)
// Clickable button tray menu entry.
+ value TRAYENTRY_BUTTON (0x00000001)
// Toggleable checkbox tray menu entry.
+ value TRAYENTRY_CHECKBOX (0x00000002)
// Checked state for a checkbox tray menu entry.
+ value TRAYENTRY_CHECKED (0x40000000)
// Disabled (greyed-out) tray menu entry.
+ value TRAYENTRY_DISABLED (0x80000000)
// Submenu parent tray menu entry.
+ value TRAYENTRY_SUBMENU (0x00000004)
// Center the window on the display.
+ value WINDOWPOS_CENTERED (0x2fff0000)
// Let the window manager choose the window position.
+ value WINDOWPOS_UNDEFINED (0x1fff0000)
// Window should always be above others.
+ value WINDOW_ALWAYS_ON_TOP (0x0000000000010000)
// No window decoration.
+ value WINDOW_BORDERLESS (0x0000000000000010)
// Window is not created by SDL (external native handle).
+ value WINDOW_EXTERNAL (0x0000000000000800)
// Window fills the browser document (Emscripten).
+ value WINDOW_FILL_DOCUMENT (0x0000000000200000)
// Window is in fullscreen mode.
+ value WINDOW_FULLSCREEN (0x0000000000000001)
// Window is neither mapped onto the desktop nor shown in the taskbar/dock.
+ value WINDOW_HIDDEN (0x0000000000000008)
// Window uses high pixel density back buffer if possible.
+ value WINDOW_HIGH_PIXEL_DENSITY (0x0000000000002000)
// Window has input focus.
+ value WINDOW_INPUT_FOCUS (0x0000000000000200)
// Window has grabbed keyboard input.
+ value WINDOW_KEYBOARD_GRABBED (0x0000000000100000)
// Window is maximized.
+ value WINDOW_MAXIMIZED (0x0000000000000080)
// Window usable with a Metal view.
+ value WINDOW_METAL (0x0000000020000000)
// Window is minimized.
+ value WINDOW_MINIMIZED (0x0000000000000040)
// Window is a modal dialog.
+ value WINDOW_MODAL (0x0000000000001000)
// Window has mouse captured (unrelated to `WINDOW_MOUSE_GRABBED`).
+ value WINDOW_MOUSE_CAPTURE (0x0000000000004000)
// Window has mouse focus.
+ value WINDOW_MOUSE_FOCUS (0x0000000000000400)
// Window has grabbed mouse input.
+ value WINDOW_MOUSE_GRABBED (0x0000000000000100)
// Window has relative mode enabled for the mouse.
+ value WINDOW_MOUSE_RELATIVE_MODE (0x0000000000008000)
// Window cannot be focused.
+ value WINDOW_NOT_FOCUSABLE (0x0000000080000000)
// Window is occluded.
+ value WINDOW_OCCLUDED (0x0000000000000004)
// Window usable with an OpenGL context.
+ value WINDOW_OPENGL (0x0000000000000002)
// Window should be treated as a popup menu.
+ value WINDOW_POPUP_MENU (0x0000000000080000)
// Window can be resized.
+ value WINDOW_RESIZABLE (0x0000000000000020)
// Window should be treated as a tooltip.
+ value WINDOW_TOOLTIP (0x0000000000040000)
// Window has a transparent framebuffer.
+ value WINDOW_TRANSPARENT (0x0000000040000000)
// Window should be treated as a utility window.
+ value WINDOW_UTILITY (0x0000000000020000)
// Window usable with a Vulkan surface.
+ value WINDOW_VULKAN (0x0000000010000000)
```

## Enums for 'main'

```js
// Audio sample format for `AudioSpec`.
+ enum AudioFormat : u32 { unsigned8 (0x0008), signed8 (0x8008), signed16 (0x8010), signed32 (0x8020), float32 (0x8120) }
// Blend factor for `compose_custom_blend_mode()`.
+ enum BlendFactor : i32 { zero (1), one (2), src_color (3), one_minus_src_color (4), src_alpha (5), one_minus_src_alpha (6), dst_color (7), one_minus_dst_color (8), dst_alpha (9), one_minus_dst_alpha (10) }
// Blend operation for `compose_custom_blend_mode()`.
+ enum BlendOperation : i32 { add (1), subtract (2), rev_subtract (3), minimum (4), maximum (5) }
// User permission state for an opened camera (`SDL_CameraPermissionState`).
+ enum CameraPermission : i32 { denied (-1), pending (0), approved (1) }
// Physical mounting position of a camera (`SDL_CameraPosition`).
+ enum CameraPosition : i32 { unknown (0), front_facing (1), back_facing (2) }
// Physical or logical display orientation (`SDL_DisplayOrientation`).
+ enum DisplayOrientation : i32 { unknown (0), landscape (1), landscape_flipped (2), portrait (3), portrait_flipped (4) }
// Action mode for `peep_events()` (`SDL_EventAction`).
+ enum EventAction : i32 { add (0), peek (1), get (2) }
// Window attention-flash operation for `Window.flash()`.
+ enum FlashOperation : i32 { cancel (0), briefly (1), until_focused (2) }
// Texture flip orientation flags for `Renderer.render_texture_rotated`.
+ enum FlipMode : i32 { none (0), horizontal (1), vertical (2), horizontal_and_vertical (3) }
// Standard OS user directories for `get_user_folder()` (`SDL_Folder`).
+ enum Folder : i32 { home (0), desktop (1), documents (2), downloads (3), music (4), pictures (5), publicshare (6), savedgames (7), screenshots (8), templates (9), videos (10) }
// Standard SDL3 gamepad analog axes.
+ enum GamepadAxis : i32 { invalid (-1), left_x (0), left_y (1), right_x (2), right_y (3), left_trigger (4), right_trigger (5) }
// Standard SDL3 gamepad button identifiers (Xbox/PlayStation/Nintendo positional layout).
+ enum GamepadButton : i32 { invalid (-1), south (0), east (1), west (2), north (3), back (4), guide (5), start (6), left_stick (7), right_stick (8), left_shoulder (9), right_shoulder (10), dpad_up (11), dpad_down (12), dpad_left (13), dpad_right (14), misc1 (15), right_paddle1 (16), left_paddle1 (17), right_paddle2 (18), left_paddle2 (19), touchpad (20), misc2 (21), misc3 (22), misc4 (23), misc5 (24), misc6 (25) }
// Gamepad hardware type (`SDL_GamepadType`).
+ enum GamepadType : i32 { unknown (0), standard (1), xbox360 (2), xboxone (3), ps3 (4), ps4 (5), ps5 (6), nintendo_switch_pro (7), nintendo_switch_joycon_left (8), nintendo_switch_joycon_right (9), nintendo_switch_joycon_pair (10), gamecube (11) }
// Priority level for `set_hint_with_priority()` (`SDL_HintPriority`).
+ enum HintPriority : i32 { default_ (0), normal (1), override_ (2) }
// Result returned from a `Window.set_hit_test()` callback for custom borderless windows.
+ enum HitTestResult : i32 { normal (0), draggable (1), resize_top_left (2), resize_top (3), resize_top_right (4), resize_right (5), resize_bottom_right (6), resize_bottom (7), resize_bottom_left (8), resize_left (9) }
// How logical presentation maps a virtual canvas onto the physical renderer output.
+ enum LogicalPresentation : i32 { disabled (0), stretch (1), letterbox (2), overscan (3), integer_scale (4) }
// System or device battery/power state (`SDL_PowerState`).
+ enum PowerState : i32 { error (-1), unknown (0), on_battery (1), no_battery (2), charging (3), charged (4) }
// Taskbar/dock window progress indicator state (`SDL_ProgressState`).
+ enum ProgressState : i32 { invalid (-1), none (0), indeterminate (1), normal (2), paused (3), error (4) }
// Texture sampling / scaling filter mode.
+ enum ScaleMode : i32 { nearest (0), linear (1), pixelart (2) }
// Physical sensor kind (`SDL_SensorType`).
+ enum SensorType : i32 { invalid (-1), unknown (0), accel (1), gyro (2), accel_l (3), gyro_l (4), accel_r (5), gyro_r (6) }
// Standard OS cursor shapes.
+ enum SystemCursor : i32 { default_ (0), text (1), wait (2), crosshair (3), progress (4), nwse_resize (5), nesw_resize (6), ew_resize (7), ns_resize (8), move (9), not_allowed (10), pointer (11) }
// OS color scheme preference returned by `get_system_theme()`.
+ enum SystemTheme : i32 { unknown (0), light (1), dark (2) }
// Access pattern for an SDL3 texture.
+ enum TextureAccess : i32 { static_ (0), streaming (1), target (2) }
// Touch input device classification (`SDL_TouchDeviceType`).
+ enum TouchDeviceType : i32 { invalid (-1), direct (0), indirect_absolute (1), indirect_relative (2) }
```

## Functions for 'main'

```js
// Adds a controller mapping string in SDL GameControllerDB format (`1` = added, `0` = updated, `-1` = error).
+ fn add_gamepad_mapping(mapping: local &[u8]) i32
// Captures or releases mouse input outside of the application windows (useful for drag operations).
+ fn capture_mouse(enabled: bool) bool
// Clears all data currently owned by this process on the system clipboard.
+ fn clear_clipboard_data() bool
// Clears any previous error message on the current thread.
+ fn clear_error() bool
// Composes a custom `SDL_BlendMode` from separate color and alpha factors and operations.
+ fn compose_custom_blend_mode(src_color: BlendFactor, dst_color: BlendFactor, color_op: BlendOperation, src_alpha: BlendFactor, dst_alpha: BlendFactor, alpha_op: BlendOperation) u32
// Returns `true` if the OS mouse cursor is currently visible.
+ fn cursor_visible() bool
// Sleeps the current thread for at least `ms` milliseconds.
+ fn delay(ms: u32) void
// Sleeps the current thread for at least `ns` nanoseconds.
+ fn delay_ns(ns: u64) void
// Sleeps the current thread with high precision for at least `ns` nanoseconds.
+ fn delay_precise(ns: u64) void
// Prevents the OS screensaver from activating (e.g. during gameplay or video playback).
+ fn disable_screen_saver() bool
// Allows the OS screensaver to activate while the application is idle.
+ fn enable_screen_saver() bool
// Returns `true` if `event_type` is currently enabled.
+ fn event_enabled(event_type: u32) bool
// Removes all queued events of `event_type`.
+ fn flush_event(event_type: u32) void
// Removes all queued events in `[min_type, max_type]`.
+ fn flush_events(min_type: u32, max_type: u32) void
// Returns `(spec, sample_frames)` for audio device `device_id`, or `null` on failure.
+ fn get_audio_device_format(device_id: u32) ?(AudioSpec, i32)
// Returns the gain multiplier for audio device `device_id`, or `-1.0` on error.
+ fn get_audio_device_gain(device_id: u32) f32
// Returns the human-readable name of audio device `device_id`, or `""` if unknown.
+ fn get_audio_device_name(device_id: u32) String
// Returns the name of the audio driver at `index`, or `""` if out of range.
+ fn get_audio_driver(index: i32) String
// Returns the device IDs of all available physical audio playback devices. Requires `INIT_AUDIO`.
+ fn get_audio_playback_devices() Array[u32]
// Returns the device IDs of all available physical audio recording devices. Requires `INIT_AUDIO`.
+ fn get_audio_recording_devices() Array[u32]
// Returns the directory containing the running application executable (ends with path separator), or `""`.
+ fn get_base_path() String
// Returns the name of the camera driver at `index`, or `""` if out of range.
+ fn get_camera_driver(index: i32) String
// Returns the human-readable name of camera `instance_id`, or `""`.
+ fn get_camera_name(instance_id: u32) String
// Returns the mounting position of camera `instance_id`.
+ fn get_camera_position(instance_id: u32) CameraPosition
// Returns the list of supported native formats for camera `instance_id`.
+ fn get_camera_supported_formats(instance_id: u32) Array[CameraSpec]
// Returns the instance IDs of all connected cameras. Requires `INIT_CAMERA`.
+ fn get_cameras() Array[u32]
// Retrieves clipboard data for `mime_type` into a newly allocated `Array[u8]`, or `null` if unavailable.
+ fn get_clipboard_data(mime_type: String) ?Array[u8]
// Buffer-reusing clipboard read that copies data for `mime_type` directly into `out`.
+ fn get_clipboard_data_into(mime_type: String, out: local mut &[u8]) ?uint
// Returns the current UTF-8 text from the system clipboard, or `""` if empty or unavailable.
+ fn get_clipboard_text() String
// Finds the closest supported fullscreen `DisplayMode` on `display_id`, or `null` if none matches.
+ fn get_closest_fullscreen_display_mode(display_id: u32, w: i32, h: i32, refresh_rate: f32 (0.0), include_high_density_modes: bool (true)) ?DisplayMode
// Returns the L1 CPU cache line size in bytes.
+ fn get_cpu_cache_line_size() i32
// Returns the name of the currently initialized audio driver, or `""` if not initialized.
+ fn get_current_audio_driver() String
// Returns the name of the active camera driver, or `""` if not initialized.
+ fn get_current_camera_driver() String
// Returns the currently active `DisplayMode` for `display_id`, or `null` on error.
+ fn get_current_display_mode(display_id: u32) ?DisplayMode
// Returns the current orientation of `display_id`.
+ fn get_current_display_orientation(display_id: u32) DisplayOrientation
// Returns the name of the currently initialized video driver, or `""` if not initialized.
+ fn get_current_video_driver() String
// Returns the current desktop `DisplayMode` for `display_id`, or `null` on error.
+ fn get_desktop_display_mode(display_id: u32) ?DisplayMode
// Returns the desktop bounds rectangle of `display_id` in global screen coordinates, or `null` on error.
+ fn get_display_bounds(display_id: u32) ?Rect
// Returns the HiDPI content scale factor for `display_id` (e.g. `1.0`, `1.5`, `2.0`), or `0.0` on error.
+ fn get_display_content_scale(display_id: u32) f32
// Returns the display ID containing `point` in global desktop coordinates, or `0` on failure.
+ fn get_display_for_point(point: Point) u32
// Returns the display ID containing the largest area of `rect`, or `0` on failure.
+ fn get_display_for_rect(rect: Rect) u32
// Returns the human-readable name of `display_id`, or `""` if unknown.
+ fn get_display_name(display_id: u32) String
// Returns the usable desktop bounds (excluding docks/taskbars) of `display_id`, or `null` on error.
+ fn get_display_usable_bounds(display_id: u32) ?Rect
// Returns the display IDs of all connected monitors.
+ fn get_displays() Array[u32]
// Returns the last SDL3 error message on the current thread, or `""` if none is set.
+ fn get_error() String
// Returns all supported exclusive fullscreen display modes for `display_id`.
+ fn get_fullscreen_display_modes(display_id: u32) Array[DisplayMode]
// Returns the human-readable name of gamepad `instance_id` without opening it, or `""`.
+ fn get_gamepad_name_for_id(instance_id: u32) String
// Returns the `GamepadType` of `instance_id` without opening it.
+ fn get_gamepad_type_for_id(instance_id: u32) GamepadType
// Returns the instance IDs of all currently connected gamepads. Requires `INIT_GAMEPAD`.
+ fn get_gamepads() Array[u32]
// Returns `(button_mask, x, y)` for the mouse position in global desktop coordinates.
+ fn get_global_mouse_state() (u32, f32, f32)
// Returns a non-owning handle to the window that currently has input grabbed, or `null`.
+ fn get_grabbed_window() ?Window
// Returns the human-readable name of haptic device `instance_id`, or `""`.
+ fn get_haptic_name_for_id(instance_id: u32) String
// Returns the instance IDs of all available haptic devices. Requires `INIT_HAPTIC`.
+ fn get_haptics() Array[u32]
// Returns the current value of an SDL3 hint, or `null` if unset.
+ fn get_hint(name: String) ?String
// Returns the boolean value of an SDL3 hint, or `default_value` if unset.
+ fn get_hint_boolean(name: local &[u8], default_value: bool (false)) bool
// Returns the name of joystick `instance_id` without opening it, or `""`.
+ fn get_joystick_name_for_id(instance_id: u32) String
// Returns the instance IDs of all currently connected joysticks. Requires `INIT_JOYSTICK`.
+ fn get_joysticks() Array[u32]
// Looks up the `SDLK_*` keycode for a human-readable key name, or `SDLK_UNKNOWN`.
+ fn get_key_from_name(name: local &[u8]) u32
// Maps a physical `SCANCODE_*` and modifier mask to its layout-dependent `SDLK_*` keycode.
+ fn get_key_from_scancode(scancode: u32, modstate: u16 (0), key_event: bool (false)) u32
// Returns the human-readable name for a keycode (`SDLK_*`), or `""` if unknown.
+ fn get_key_name(key: u32) String
// Returns a non-owning handle to the window that currently has keyboard focus, or `null`.
+ fn get_keyboard_focus() ?Window
// Returns a zero-copy slice of SDL's internal keyboard state indexed by `SCANCODE_*`.
+ fn get_keyboard_state() local &[bool]
// Returns the current keyboard modifier bitmask (`KMOD_*`).
+ fn get_mod_state() u16
// Returns a non-owning handle to the window that currently has mouse focus, or `null`.
+ fn get_mouse_focus() ?Window
// Returns `(button_mask, x, y)` for the mouse position relative to the focused window in logical coordinates.
+ fn get_mouse_state() (u32, f32, f32)
// Returns the natural (unrotated) orientation of `display_id`.
+ fn get_natural_display_orientation(display_id: u32) DisplayOrientation
// Returns the number of built-in audio drivers.
+ fn get_num_audio_drivers() i32
// Returns the number of built-in camera drivers.
+ fn get_num_camera_drivers() i32
// Returns the number of logical CPU cores available on the system.
+ fn get_num_logical_cpu_cores() i32
// Returns the number of available 2D renderer drivers.
+ fn get_num_render_drivers() i32
// Returns the number of built-in video drivers.
+ fn get_num_video_drivers() i32
// Returns the current value of the platform's high-resolution performance counter.
+ fn get_performance_counter() u64
// Returns the tick frequency (counts per second) of `get_performance_counter()`.
+ fn get_performance_frequency() u64
// Returns the human-readable SDL3 name of `format` (e.g. `"SDL_PIXELFORMAT_ABGR8888"`).
+ fn get_pixel_format_name(format: u32) String
// Returns the operating system platform name (e.g. `"Linux"`, `"Windows"`, `"macOS"`).
+ fn get_platform() String
// Returns the current system battery and power state.
+ fn get_power_info() PowerInfo
// Returns the writable OS-appropriate user preferences/save directory for `(org, app)`, creating it if needed.
+ fn get_pref_path(org: local &[u8], app: local &[u8]) String
// Returns the user's preferred locales ordered by priority.
+ fn get_preferred_locales() Array[Locale]
// Returns the display ID of the primary monitor, or `0` on failure.
+ fn get_primary_display() u32
// Returns the current UTF-8 text from the X11/Wayland primary selection, or `""` if unavailable.
+ fn get_primary_selection_text() String
// Returns `(button_mask, dx, dy)` for mouse motion delta since the last call to `get_relative_mouse_state()`.
+ fn get_relative_mouse_state() (u32, f32, f32)
// Returns the name of the 2D renderer driver at `index`, or `""` if out of range.
+ fn get_render_driver(index: i32) String
// Returns the VCS revision string of the linked SDL3 build.
+ fn get_revision() String
// Maps a layout-dependent `SDLK_*` keycode back to `(scancode, required_modstate)`.
+ fn get_scancode_from_key(key: u32) (u32, u16)
// Looks up the `SCANCODE_*` value for a human-readable scancode name, or `SCANCODE_UNKNOWN`.
+ fn get_scancode_from_name(name: local &[u8]) u32
// Returns the human-readable name for a physical `SCANCODE_*`, or `""` if unknown.
+ fn get_scancode_name(scancode: u32) String
// Returns the human-readable name of sensor `instance_id`, or `""`.
+ fn get_sensor_name_for_id(instance_id: u32) String
// Returns the `SensorType` of sensor `instance_id`.
+ fn get_sensor_type_for_id(instance_id: u32) SensorType
// Returns the instance IDs of all available sensors. Requires `INIT_SENSOR`.
+ fn get_sensors() Array[u32]
// Returns the alignment in bytes required for SIMD allocations on this CPU.
+ fn get_simd_alignment() uint
// Returns the total system RAM in megabytes (MiB).
+ fn get_system_ram() i32
// Returns the OS color scheme preference (`SystemTheme.light`, `.dark`, or `.unknown`).
+ fn get_system_theme() SystemTheme
// Returns milliseconds elapsed since SDL library initialization.
+ fn get_ticks() u64
// Returns nanoseconds elapsed since SDL library initialization.
+ fn get_ticks_ns() u64
// Returns the human-readable name of touch device `touch_id`, or `""` if unknown.
+ fn get_touch_device_name(touch_id: u64) String
// Returns the type classification of touch device `touch_id`.
+ fn get_touch_device_type(touch_id: u64) TouchDeviceType
// Returns the touch device IDs of all registered touch devices.
+ fn get_touch_devices() Array[u64]
// Returns all currently active fingers on touch device `touch_id`.
+ fn get_touch_fingers(touch_id: u64) Array[Finger]
// Returns the path to a standard OS user folder (`Folder.home`, `.documents`, `.downloads`, etc.), or `""`.
+ fn get_user_folder(folder: Folder) String
// Returns the linked SDL3 version number encoded as `major * 1_000_000 + minor * 1_000 + patch`.
+ fn get_version() i32
// Returns the name of the video driver at `index`, or `""` if out of range.
+ fn get_video_driver(index: i32) String
// Returns non-owning handles to all currently valid SDL windows.
+ fn get_windows() Array[Window]
// Calculates the total byte size of a texture with the given format and dimensions.
+ fn gpu_calculate_texture_format_size(format: i32, width: u32, height: u32, depth_or_layer_count: u32 (1)) u32
// Returns the name of the GPU driver at `index`, or `""` if out of range.
+ fn gpu_driver_name(index: i32) String
// Returns the number of available GPU drivers.
+ fn gpu_num_drivers() i32
// Converts a `GPU_TEXTUREFORMAT_*` value to its matching `PIXELFORMAT_*` value, or `0` if none.
+ fn gpu_pixel_format_from_texture_format(format: i32) u32
// Returns whether a GPU driver supports the configuration in `props`.
+ fn gpu_supports_properties(props: Properties) bool
// Returns whether the platform supports any of the requested shader formats.
+ fn gpu_supports_shader_formats(format_flags: u32, name: ?String (null)) bool
// Converts a `PIXELFORMAT_*` value to its matching `GPU_TEXTUREFORMAT_*` value, or `GPU_TEXTUREFORMAT_INVALID`.
+ fn gpu_texture_format_from_pixel_format(format: u32) i32
// Returns the texel block size in bytes for a GPU texture format.
+ fn gpu_texture_format_texel_block_size(format: i32) u32
// Returns `true` if the system clipboard offers data in `mime_type` (e.g. `"image/png"`, `"text/html"`).
+ fn has_clipboard_data(mime_type: String) bool
// Returns `true` if the system clipboard currently contains non-empty text.
+ fn has_clipboard_text() bool
// Checks whether at least one event of `event_type` is currently in the event queue.
+ fn has_event(event_type: u32) bool
// Checks whether any event in `[min_type, max_type]` is currently in the event queue.
+ fn has_events(min_type: u32, max_type: u32) bool
// Returns `true` if a keyboard device is connected.
+ fn has_keyboard() bool
// Returns `true` if a mouse device is connected.
+ fn has_mouse() bool
// Returns `true` if the primary selection currently contains non-empty text.
+ fn has_primary_selection_text() bool
// Returns `true` if the platform supports an on-screen virtual keyboard.
+ fn has_screen_keyboard_support() bool
// Hides the OS mouse cursor.
+ fn hide_cursor() bool
// Initializes the specified SDL3 subsystems (e.g. `INIT_VIDEO | INIT_AUDIO`).
+ fn init(flags: u32) void !SdlError
// Initializes additional SDL3 subsystems after `init()`.
+ fn init_subsystem(flags: u32) void !SdlError
// Returns `true` if `instance_id` corresponds to a supported SDL3 gamepad.
+ fn is_gamepad(instance_id: u32) bool
// Returns `true` if the physical key identified by `scancode` (`SCANCODE_*`) is currently pressed.
+ fn is_scancode_pressed(scancode: u32) bool
// Loads a RIFF WAV audio file from `path` into a managed `WavData` buffer.
+ fn load_wav(path: local &[u8]) WavData !SdlError
// Decodes a RIFF WAV file directly from in-memory `bytes` into a managed `WavData` buffer.
+ fn load_wav_bytes(bytes: local &[u8]) WavData !SdlError
// Mixes `src` audio samples into `dst` in-place at `volume` (`0.0..1.0`) using `format` (`AUDIO_*`).
+ fn mix_audio(dst: local mut &[u8], src: local &[u8], format: u32, volume: f32 (1.0)) bool
// Opens a URL or URI in the user's default OS handler (e.g. web browser or file manager).
+ fn open_url(url: String) bool
// Adds, peeks, or removes up to `events.length` events matching `[min_type, max_type]` without allocating.
+ fn peep_events(events: local mut &[Event], action: EventAction, min_type: u32 (0), max_type: u32 (0xffffffff)) i32
// Returns the bytes per pixel for a packed/array `PIXELFORMAT_*` constant, or `0` for FourCC/planar formats.
+ fn pixel_format_bpp(format: u32) u32
// Polls the next queued event, returning `null` when the queue is empty.
+ fn poll_event() ?Event
// Zero-copy event poll that writes directly into `out`. Returns `true` if an event was dequeued.
+ fn poll_event_into(out: local mut &Event) bool
// Polls up to `out.length` queued events directly into `out` without per-event struct copies.
+ fn poll_events_into(out: local mut &[Event]) uint
// Pumps the OS event loop, updating input state arrays. Must be called on the main thread.
+ fn pump_events() void
// Pushes an event (such as `Event.quit()` or `Event.user(...)`) onto the SDL3 event queue.
+ fn push_event(event: Event) bool
// Shuts down all initialized SDL3 subsystems. Call once before exiting.
+ fn quit() void
// Shuts down specific SDL3 subsystems initialized earlier.
+ fn quit_subsystem(flags: u32) void
// Reserves `num` custom event types starting at the returned base ID, or returns `0` on failure.
+ fn register_events(num: i32) u32
// Resets an SDL3 hint back to its default value.
+ fn reset_hint(name: local &[u8]) bool
// Resets all SDL3 hints back to their default values.
+ fn reset_hints() void
// Returns `true` if the OS screensaver is currently allowed to activate.
+ fn screen_saver_enabled() bool
// Sets application metadata (name, version, reverse-DNS identifier) used by OS integration.
+ fn set_app_metadata(name: local &[u8], version: ?local &[u8] (null), identifier: ?local &[u8] (null)) bool
// Sets the gain multiplier (`0.0` = silence, `1.0` = unity) for audio device `device_id`.
+ fn set_audio_device_gain(device_id: u32, gain: f32) bool
// Publishes one or more MIME-typed representations to the system clipboard.
+ fn set_clipboard_data(items: local &[ClipboardData]) bool
// Copies UTF-8 `text` to the system clipboard.
+ fn set_clipboard_text(text: String) bool
// Enables or disables reporting of `event_type` into the event queue.
+ fn set_event_enabled(event_type: u32, enabled: bool) void
// Sets an SDL3 configuration hint (call before `init()` for driver/startup hints).
+ fn set_hint(name: String, value: String) bool
// Sets an SDL3 configuration hint with an explicit priority (`HintPriority.default_`, `.normal`, `.override_`).
+ fn set_hint_with_priority(name: local &[u8], value: local &[u8], priority: HintPriority) bool
// Overrides the current keyboard modifier bitmask (`KMOD_*`).
+ fn set_mod_state(modstate: u16) void
// Sets UTF-8 `text` in the X11/Wayland primary selection.
+ fn set_primary_selection_text(text: String) bool
// Shows the OS mouse cursor.
+ fn show_cursor() bool
// Displays a native modal message box with custom `buttons`, returning the clicked button's `button_id`.
+ fn show_message_box(flags: u32, title: String, message: String, buttons: local &[MessageBoxButton], window: ?Window (null)) i32 !SdlError
// Opens a native OS "Open File" dialog asynchronously.
+ fn show_open_file_dialog(callback: fn(Array[String], i32)(), window: ?Window (null), filters: local &[DialogFileFilter] ([DialogFileFilter]{}), default_location: String (""), allow_many: bool (false)) void
// Opens a native OS "Select Folder" dialog asynchronously.
+ fn show_open_folder_dialog(callback: fn(Array[String], i32)(), window: ?Window (null), default_location: String (""), allow_many: bool (false)) void
// Opens a native OS "Save File" dialog asynchronously.
+ fn show_save_file_dialog(callback: fn(Array[String], i32)(), window: ?Window (null), filters: local &[DialogFileFilter] ([DialogFileFilter]{}), default_location: String ("")) void
// Displays a simple native modal message box with `MESSAGEBOX_*` flags.
+ fn show_simple_message_box(flags: u32, title: String, message: String, window: ?Window (null)) bool
// Manually updates the state of all open gamepads.
+ fn update_gamepads() void
// Manually updates the state of all open joysticks (called automatically by event pumping).
+ fn update_joysticks() void
// Manually updates the state of all open sensors.
+ fn update_sensors() void
// Blocks until the next event is available, returning `null` on error.
+ fn wait_event() ?Event
// Zero-copy blocking event wait that writes directly into `out`.
+ fn wait_event_into(out: local mut &Event) bool
// Blocks up to `timeout_ms` milliseconds for the next event, returning `null` on timeout or error.
+ fn wait_event_timeout(timeout_ms: i32) ?Event
// Zero-copy timed event wait that writes directly into `out`.
+ fn wait_event_timeout_into(out: local mut &Event, timeout_ms: i32) bool
// Warps the mouse cursor to `(x, y)` in global desktop coordinates.
+ fn warp_mouse_global(x: f32, y: f32) bool
// Warps the mouse cursor to `(x, y)` in logical coordinates within `window` (or the focused window if `null`).
+ fn warp_mouse_in_window(window: ?Window, x: f32, y: f32) void
// Returns a bitmask of the specified subsystems (or all subsystems if `flags == 0`) that are initialized.
+ fn was_init(flags: u32 (0)) u32
```

## Classes for 'main'

```js
// A logical SDL3 audio device (`SDL_AudioDeviceID`) to which multiple `AudioStream`s can be bound and mixed.
+ class AudioDevice {
    // Binds a standalone `AudioStream` to this device for mixed playback or capture.
    + fn bind_stream(stream: AudioStream) bool
    // Closes this logical audio device. Safe to call multiple times.
    + fn close() void
    // Alias for `close()`.
    + fn destroy() void
    // Returns `(spec, sample_frames)` of this device, or `null` on failure.
    + fn format() ?(AudioSpec, i32)
    // Returns the master gain multiplier for this logical device, or `-1.0` on error.
    + fn gain() f32
    // Returns the logical `SDL_AudioDeviceID`, or `0` if closed.
    + fn id() u32
    // Returns `true` if this logical device is paused.
    + fn is_paused() bool
    // Returns `true` if this device is still open.
    + get is_valid: bool
    // Opens a logical audio device for `device_id` with an optional desired `spec`.
    + static fn open(device_id: u32, spec: ?AudioSpec (null)) AudioDevice !SdlError
    // Opens the system's default audio playback device.
    + static fn open_default_playback(spec: ?AudioSpec (null)) AudioDevice !SdlError
    // Opens the system's default audio recording device.
    + static fn open_default_recording(spec: ?AudioSpec (null)) AudioDevice !SdlError
    // Pauses audio processing on this logical device.
    + fn pause() bool
    // Resumes audio processing on this logical device.
    + fn resume() bool
    // Sets the master gain multiplier for this logical device.
    + fn set_gain(gain: f32) bool
    // Unbinds `stream` from its audio device.
    + fn unbind_stream(stream: AudioStream) void
}
```

```js
// Audio device hotplug/format change event (`SDL_AudioDeviceEvent`).
+ struct AudioDeviceEvent {
    + recording: bool
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Audio stream format specification (`SDL_AudioSpec`).
+ struct AudioSpec {
    + channels: i32
    + format: u32
    + freq: i32

    // Constructs an `AudioSpec` using a typed `AudioFormat`.
    + static fn create(format: AudioFormat, channels: i32, freq: i32) AudioSpec
}
```

```js
// An SDL3 audio stream (`SDL_AudioStream`) for playback, recording, resampling, and format conversion.
+ class AudioStream {
    // Returns the number of converted bytes currently available to read via `get_data_into()`, or `-1` on error.
    + fn available_bytes() i32
    // Discards all currently queued audio data from the stream.
    + fn clear() bool
    // Creates a standalone audio stream for resampling, channel conversion, or binding to an `AudioDevice`.
    + static fn create(src_spec: ?AudioSpec (null), dst_spec: ?AudioSpec (null)) AudioStream !SdlError
    // Destroys the audio stream and closes its associated audio device. Safe to call multiple times.
    + fn destroy() void
    // Returns the `SDL_AudioDeviceID` this stream is bound to, or `0` if unbound.
    + fn device_id() u32
    // Marks the end of an input burst so SDL3 flushes any buffered resampler samples.
    + fn flush() bool
    // Returns the current frequency/pitch ratio, or `0.0` on error.
    + fn frequency_ratio() f32
    // Returns the current stream gain multiplier, or `-1.0` on error.
    + fn gain() f32
    // Reads converted/recorded PCM bytes directly into caller-provided `out` without allocating.
    + fn get_data_into(out: local mut &[u8]) i32
    // Returns `(src_spec, dst_spec)` currently configured on this stream, or `null` on error.
    + fn get_format() ?(AudioSpec, AudioSpec)
    // Returns `true` if the bound audio device is currently paused.
    + fn is_paused() bool
    // Returns `true` if this stream has not been destroyed.
    + get is_valid: bool
    // Locks the stream mutex for serialized multi-threaded access.
    + fn lock() bool
    // Opens an audio stream bound to `device_id` (`AUDIO_DEVICE_DEFAULT_PLAYBACK`, `AUDIO_DEVICE_DEFAULT_RECORDING`, or a specific SDL3 audio device ID).
    + static fn open(device_id: u32, spec: AudioSpec) AudioStream !SdlError
    // Opens an audio stream on the system's default playback device using `spec`.
    + static fn open_default_playback(spec: AudioSpec) AudioStream !SdlError
    // Opens an audio stream on the system's default recording (microphone) device using `spec`.
    + static fn open_default_recording(spec: AudioSpec) AudioStream !SdlError
    // Pauses audio playback/recording on the bound device.
    + fn pause() bool
    // Queues raw PCM bytes into the stream for playback.
    + fn put_data(data: local &[u8]) bool
    // Queues 32-bit float PCM samples directly into the stream without copying.
    + fn put_data_f32(samples: local &[f32]) bool
    // Queues signed 16-bit PCM samples directly into the stream without copying.
    + fn put_data_i16(samples: local &[i16]) bool
    // Returns the number of bytes currently queued in the stream, or `-1` on error.
    + fn queued_bytes() i32
    // Returns the raw `SDL_AudioStream*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Starts or resumes audio playback/recording on the bound device.
    + fn resume() bool
    // Updates the input and/or output `AudioSpec` of this stream (pass `null` to leave unchanged).
    + fn set_format(src_spec: ?AudioSpec (null), dst_spec: ?AudioSpec (null)) bool
    // Sets the pitch/playback speed multiplier (`1.0` = normal, `2.0` = double speed/octave up).
    + fn set_frequency_ratio(ratio: f32) bool
    // Sets the stream output volume multiplier (`0.0` = silence, `1.0` = unity gain).
    + fn set_gain(gain: f32) bool
    // Unbinds this stream from its currently bound `AudioDevice`.
    + fn unbind() void
    // Unlocks the stream mutex.
    + fn unlock() bool
}
```

```js
// An opened SDL3 camera capture device (`SDL_Camera`). Call `close()` when done.
+ class Camera {
    // Acquires the next available video frame without blocking, or `null` if none is ready.
    + fn acquire_frame() ?CameraFrame
    // Closes the camera device. Safe to call multiple times.
    + fn close() void
    // Alias for `close()`.
    + fn destroy() void
    // Returns the active negotiated `CameraSpec`, or `null` on failure.
    + fn format() ?CameraSpec
    // Returns the camera's instance ID, or `0` if closed.
    + fn id() u32
    // Returns `true` if this camera handle is open.
    + get is_valid: bool
    // Opens camera `instance_id` with an optional desired `spec`.
    + static fn open(instance_id: u32, spec: ?CameraSpec (null)) Camera !SdlError
    // Returns the current OS camera permission state.
    + fn permission() CameraPermission
    // Returns the raw `SDL_Camera*` pointer, or `null` if closed.
    + fn raw_handle() ?ptr
}
```

```js
// Camera device hotplug/permission event (`SDL_CameraDeviceEvent`).
+ struct CameraDeviceEvent {
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// A video frame acquired from a `Camera`. Call `release()` promptly when finished reading pixels.
+ class CameraFrame {
    // Returns `true` if this frame has not yet been released.
    + get is_valid: bool
    // Returns this frame back to SDL's camera buffer pool. Safe to call multiple times.
    + fn release() void
    // Non-owning `Surface` view of the camera frame pixels. Do not destroy directly; call `release()`.
    + get surface: Surface
    // Capture timestamp in nanoseconds.
    + get timestamp_ns: u64
}
```

```js
// Camera stream format specification (`SDL_CameraSpec`).
+ struct CameraSpec {
    + colorspace: u32
    + format: u32
    + framerate_denominator: i32
    + framerate_numerator: i32
    + height: i32
    + width: i32
}
```

```js
// A single MIME-typed clipboard representation passed to `set_clipboard_data()`.
+ struct ClipboardData {
    + data: &[u8]
    + mime_type: String
}
```

```js
// Clipboard contents updated event (`SDL_ClipboardEvent`).
+ struct ClipboardEvent {
    + num_mime_types: i32
    + owner: bool
    + timestamp: u64
    + type: u32

    // Copies the offered clipboard MIME types into a managed array.
    + fn mime_types() Array[String]
}
```

```js
// 8-bit-per-channel RGBA color (`SDL_Color`).
+ struct Color {
    + a: u8
    + b: u8
    + g: u8
    + r: u8

    // Constructs an opaque `Color` (`a = 255`).
    + static fn rgb(r: u8, g: u8, b: u8) Color
    // Constructs a `Color` with explicit alpha.
    + static fn rgba(r: u8, g: u8, b: u8, a: u8) Color
    // Converts this 8-bit color to a normalized floating-point `FColor` in `[0.0, 1.0]`.
    + fn to_fcolor() FColor
}
```

```js
// An SDL3 system or custom mouse cursor. Call `destroy()` when done.
+ class Cursor {
    // Activates this cursor as the current OS mouse cursor.
    + fn apply() bool
    // Creates a custom 1-bit monochrome cursor from MSB-first `data` and `mask` bitmaps (`w` must be a multiple of 8).
    + static fn create(data: local &[u8], mask: local &[u8], w: i32, h_size: i32, hot_x: i32 (0), hot_y: i32 (0)) Cursor !SdlError
    // Returns a non-owning handle to the currently active cursor, or `null`.
    + static fn current() ?Cursor
    // Destroys the cursor if owned. Safe to call multiple times.
    + fn destroy() void
    // Creates a custom full-color cursor from a `Surface` with hotspot `(hot_x, hot_y)`.
    + static fn from_surface(surface: Surface, hot_x: i32 (0), hot_y: i32 (0)) Cursor !SdlError
    // Returns a non-owning handle to the OS default cursor, or `null`.
    + static fn get_default() ?Cursor
    // Returns `true` if this cursor has not been destroyed.
    + get is_valid: bool
    // Returns the raw `SDL_Cursor*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Creates one of the standard OS system cursors.
    + static fn system(kind: SystemCursor) Cursor !SdlError
}
```

```js
// Extension filter for native file dialogs (e.g. `DialogFileFilter{ name: "Images", pattern: "png;jpg" }`).
+ struct DialogFileFilter {
    + name: String
    + pattern: String
}
```

```js
// Display state change event (`SDL_DisplayEvent`).
+ struct DisplayEvent {
    + data1: i32
    + data2: i32
    + display_id: u32
    + timestamp: u64
    + type: u32
}
```

```js
// Display mode description returned by `get_desktop_display_mode()` (`SDL_DisplayMode`).
+ struct DisplayMode {
    + display_id: u32
    + format: u32
    + h: i32
    + pixel_density: f32
    + refresh_rate: f32
    + refresh_rate_denominator: i32
    + refresh_rate_numerator: i32
    + w: i32
}
```

```js
// Drag-and-drop event (`SDL_DropEvent`).
+ struct DropEvent {
    + timestamp: u64
    + type: u32
    + window_id: u32
    + x: f32
    + y: f32

    // Copies the dropped file path or text payload into a managed Valk `String`.
    + get data: String
    // Zero-copy UTF-8 byte view of the dropped path or text (valid until the next event pump).
    + fn data_bytes() local &[u8]
    // Copies the drop source identifier into a managed Valk `String`.
    + get source: String
    // Zero-copy UTF-8 byte view of the drop source (valid until the next event pump).
    + fn source_bytes() local &[u8]
}
```

```js
// 128-byte, 8-byte-aligned event union buffer matching `SDL_Event`.
+ struct Event {
    // Returns the `AudioDeviceEvent` payload if this is an audio device event, else `null`.
    + fn as_audio_device() ?AudioDeviceEvent
    // Returns the `MouseButtonEvent` payload if this is a mouse button event, else `null`.
    + fn as_button() ?MouseButtonEvent
    // Returns the `CameraDeviceEvent` payload if this is a camera device event, else `null`.
    + fn as_camera_device() ?CameraDeviceEvent
    // Returns the `ClipboardEvent` payload if this is `EVENT_CLIPBOARD_UPDATE`, else `null`.
    + fn as_clipboard() ?ClipboardEvent
    // Returns the `DisplayEvent` payload if this is a display event, else `null`.
    + fn as_display() ?DisplayEvent
    // Returns the `DropEvent` payload if this is a drag-and-drop event, else `null`.
    + fn as_drop() ?DropEvent
    // Returns the `GamepadAxisEvent` payload if this is `EVENT_GAMEPAD_AXIS_MOTION`, else `null`.
    + fn as_gamepad_axis() ?GamepadAxisEvent
    // Returns the `GamepadButtonEvent` payload if this is a gamepad button event, else `null`.
    + fn as_gamepad_button() ?GamepadButtonEvent
    // Returns the `GamepadDeviceEvent` payload if this is a gamepad device event, else `null`.
    + fn as_gamepad_device() ?GamepadDeviceEvent
    // Returns the `GamepadSensorEvent` payload if this is `EVENT_GAMEPAD_SENSOR_UPDATE`, else `null`.
    + fn as_gamepad_sensor() ?GamepadSensorEvent
    // Returns the `GamepadTouchpadEvent` payload if this is a gamepad touchpad event, else `null`.
    + fn as_gamepad_touchpad() ?GamepadTouchpadEvent
    // Returns the `JoyAxisEvent` payload if this is `EVENT_JOYSTICK_AXIS_MOTION`, else `null`.
    + fn as_joy_axis() ?JoyAxisEvent
    // Returns the `JoyBallEvent` payload if this is `EVENT_JOYSTICK_BALL_MOTION`, else `null`.
    + fn as_joy_ball() ?JoyBallEvent
    // Returns the `JoyBatteryEvent` payload if this is `EVENT_JOYSTICK_BATTERY_UPDATED`, else `null`.
    + fn as_joy_battery() ?JoyBatteryEvent
    // Returns the `JoyButtonEvent` payload if this is a joystick button event, else `null`.
    + fn as_joy_button() ?JoyButtonEvent
    // Returns the `JoyDeviceEvent` payload if this is a joystick device event, else `null`.
    + fn as_joy_device() ?JoyDeviceEvent
    // Returns the `JoyHatEvent` payload if this is `EVENT_JOYSTICK_HAT_MOTION`, else `null`.
    + fn as_joy_hat() ?JoyHatEvent
    // Returns the `KeyboardEvent` payload if this is `EVENT_KEY_DOWN` or `EVENT_KEY_UP`, else `null`.
    + fn as_key() ?KeyboardEvent
    // Returns the `KeyboardDeviceEvent` payload if this is a keyboard device event, else `null`.
    + fn as_keyboard_device() ?KeyboardDeviceEvent
    // Returns the `MouseMotionEvent` payload if this is `EVENT_MOUSE_MOTION`, else `null`.
    + fn as_motion() ?MouseMotionEvent
    // Returns the `MouseDeviceEvent` payload if this is a mouse device event, else `null`.
    + fn as_mouse_device() ?MouseDeviceEvent
    // Returns the `SensorEvent` payload if this is `EVENT_SENSOR_UPDATE`, else `null`.
    + fn as_sensor() ?SensorEvent
    // Returns the `TextInputEvent` payload if this is `EVENT_TEXT_INPUT`, else `null`.
    + fn as_text() ?TextInputEvent
    // Returns the `TextEditingEvent` payload if this is `EVENT_TEXT_EDITING`, else `null`.
    + fn as_text_editing() ?TextEditingEvent
    // Returns the `TouchFingerEvent` payload if this is a touch finger event, else `null`.
    + fn as_touch_finger() ?TouchFingerEvent
    // Returns the `UserEvent` payload if `this.type` is in `[EVENT_USER, EVENT_LAST)`, else `null`.
    + fn as_user() ?UserEvent
    // Returns the `MouseWheelEvent` payload if this is `EVENT_MOUSE_WHEEL`, else `null`.
    + fn as_wheel() ?MouseWheelEvent
    // Returns the `WindowEvent` payload if this is a window event, else `null`.
    + fn as_window() ?WindowEvent
    // Interprets this event as an `AudioDeviceEvent`. Returns an empty event on type mismatch.
    + fn audio_device() AudioDeviceEvent
    // Interprets this event as a `MouseButtonEvent`.
    + fn button() MouseButtonEvent
    // Interprets this event as a `ClipboardEvent`. Returns an empty event on type mismatch.
    + fn clipboard() ClipboardEvent
    // Interprets this event as a `DisplayEvent`.
    + fn display() DisplayEvent
    // Interprets this event as a `DropEvent`. Returns an empty event if `this.type` is not a drop event.
    + fn drop() DropEvent
    // Interprets this event as a `GamepadAxisEvent`. Returns an empty event on type mismatch.
    + fn gamepad_axis() GamepadAxisEvent
    // Interprets this event as a `GamepadButtonEvent`. Returns an empty event on type mismatch.
    + fn gamepad_button() GamepadButtonEvent
    // Interprets this event as a `GamepadDeviceEvent`. Returns an empty event on type mismatch.
    + fn gamepad_device() GamepadDeviceEvent
    // Interprets this event as a `GamepadSensorEvent`. Returns an empty event on type mismatch.
    + fn gamepad_sensor() GamepadSensorEvent
    // Interprets this event as a `GamepadTouchpadEvent`. Returns an empty event on type mismatch.
    + fn gamepad_touchpad() GamepadTouchpadEvent
    // Interprets this event as a `KeyboardEvent`.
    + fn key() KeyboardEvent
    // Interprets this event as a `MouseMotionEvent`.
    + fn motion() MouseMotionEvent
    // Creates an `EVENT_QUIT` event suitable for `push_event()`.
    + static fn quit() Event
    // Interprets this event as a `SensorEvent`. Returns an empty event on type mismatch.
    + fn sensor() SensorEvent
    // Interprets this event as a `TextInputEvent`. Returns an empty event if `this.type != EVENT_TEXT_INPUT`.
    + fn text() TextInputEvent
    // Interprets this event as a `TextEditingEvent`. Returns an empty event if `this.type != EVENT_TEXT_EDITING`.
    + fn text_editing() TextEditingEvent
    // Returns the event timestamp in nanoseconds (`common.timestamp`).
    + get timestamp: u64
    // Interprets this event as a `TouchFingerEvent`. Returns an empty event on type mismatch.
    + fn touch_finger() TouchFingerEvent
    // Returns the `SDL_EventType` discriminant of this event.
    + get type: u32
    // Creates a user-defined event suitable for `push_event()`.
    + static fn user(event_type: u32, code: i32 (0), data1: uint (0), data2: uint (0), window_id: u32 (0)) Event
    // Interprets this event as a `UserEvent`. Returns an empty event if `this.type` is not a user event.
    + fn user_event() UserEvent
    // Interprets this event as a `MouseWheelEvent`.
    + fn wheel() MouseWheelEvent
    // Interprets this event as a `WindowEvent`.
    + fn window() WindowEvent
}
```

```js
// Floating-point RGBA color (`SDL_FColor`), with components typically in `[0.0, 1.0]`.
+ struct FColor {
    + a: f32
    + b: f32
    + g: f32
    + r: f32

    // Constructs an opaque `FColor` (`a = 1.0`).
    + static fn rgb(r: f32, g: f32, b: f32) FColor
    // Constructs an `FColor` with explicit alpha.
    + static fn rgba(r: f32, g: f32, b: f32, a: f32) FColor
}
```

```js
// Floating-point 2D point (`SDL_FPoint`).
+ struct FPoint {
    + x: f32
    + y: f32
}
```

```js
// Floating-point rectangle (`SDL_FRect`).
+ struct FRect {
    + h: f32
    + w: f32
    + x: f32
    + y: f32

    // Converts this floating-point rectangle to an integer `Rect` by truncating components.
    + fn to_rect() Rect
}
```

```js
// Active touch finger state (`SDL_Finger`).
+ struct Finger {
    + id: u64
    + pressure: f32
    + x: f32
    + y: f32
}
```

```js
// An opened SDL3 game controller (`SDL_Gamepad`). Call `close()` or `destroy()` when done.
+ class Gamepad {
    // Closes the gamepad handle. Safe to call multiple times.
    + fn close() void
    // Returns `true` if the physical gamepad is still connected.
    + fn connected() bool
    // Alias for `close()` for consistency with other `valk-sdl` resource handles.
    + fn destroy() void
    // Returns the current value of analog `axis` (`-32768..32767` for sticks, `0..32767` for triggers).
    + fn get_axis(axis: GamepadAxis) i16
    // Returns the normalized floating-point value of `axis` (`[-1.0, 1.0]` for sticks, `[0.0, 1.0]` for triggers).
    + fn get_axis_normalized(axis: GamepadAxis) f32
    // Returns `true` if `button` is currently pressed.
    + fn get_button(button: GamepadButton) bool
    // Reads the latest sensor values into `out` (typically 3 floats) without allocating.
    + fn get_sensor_data(sensor_type: SensorType, out: local mut &[f32]) bool
    // Returns the sample rate in Hz for `sensor_type`, or `0.0` if unavailable.
    + fn get_sensor_data_rate(sensor_type: SensorType) f32
    // Queries the current state of `finger` on `touchpad`, or `null` on failure.
    + fn get_touchpad_finger(touchpad: i32, finger: i32) ?TouchpadFingerState
    // Returns `true` if the physical controller has `axis`.
    + fn has_axis(axis: GamepadAxis) bool
    // Returns `true` if the physical controller has `button`.
    + fn has_button(button: GamepadButton) bool
    // Returns `true` if this gamepad has a built-in `sensor_type` (e.g. `SensorType.gyro` or `.accel`).
    + fn has_sensor(sensor_type: SensorType) bool
    // Returns the joystick instance ID of this gamepad, or `0` if closed.
    + fn id() u32
    // Returns `true` if this gamepad handle is still open.
    + get is_valid: bool
    // Returns a non-owning handle to the underlying `Joystick`, or `null` if closed.
    + fn joystick() ?Joystick
    // Returns the human-readable controller name, or `""` if unknown or closed.
    + fn name() String
    // Returns the maximum simultaneous fingers supported on `touchpad`.
    + fn num_touchpad_fingers(touchpad: i32) i32
    // Returns the number of touchpads on this gamepad.
    + fn num_touchpads() i32
    // Opens the gamepad identified by `instance_id` (from `get_gamepads()` or `EVENT_GAMEPAD_ADDED`).
    + static fn open(instance_id: u32) Gamepad !SdlError
    // Returns the assigned player index (`0..`), or `-1` if unset.
    + fn player_index() i32
    // Returns `(power_state, battery_percent)` for this gamepad (`percent` is `-1` if unknown).
    + fn power_info() (PowerState, i32)
    // Returns the USB product ID of this gamepad, or `0` if unavailable.
    + fn product() u16
    // Returns the raw `SDL_Gamepad*` pointer for FFI interoperability, or `null` if closed.
    + fn raw_handle() ?ptr
    // Starts a rumble (vibration) effect on the gamepad's low/high frequency motors for `duration_ms` ms.
    + fn rumble(low_frequency: u16, high_frequency: u16, duration_ms: u32) bool
    // Starts a rumble effect on the gamepad's left and right triggers for `duration_ms` ms.
    + fn rumble_triggers(left: u16, right: u16, duration_ms: u32) bool
    // Returns `true` if `sensor_type` is currently enabled on this gamepad.
    + fn sensor_enabled(sensor_type: SensorType) bool
    // Sets the gamepad's RGB LED color, if supported.
    + fn set_led(r: u8, g: u8, b: u8) bool
    // Sets the player index (e.g. player LED indicator) for this gamepad.
    + fn set_player_index(index: i32) bool
    // Enables or disables reporting for a built-in gamepad sensor.
    + fn set_sensor_enabled(sensor_type: SensorType, enabled: bool) bool
    // Returns the controller hardware type (`GamepadType`).
    + fn type() GamepadType
    // Returns the USB vendor ID of this gamepad, or `0` if unavailable.
    + fn vendor() u16
}
```

```js
// Gamepad analog axis motion event (`SDL_GamepadAxisEvent`).
+ struct GamepadAxisEvent {
    + axis: u8
    + timestamp: u64
    + type: u32
    + value: i16
    + which: u32
}
```

```js
// Gamepad button press/release event (`SDL_GamepadButtonEvent`).
+ struct GamepadButtonEvent {
    + button: u8
    + down: bool
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Gamepad hotplug/mapping event (`SDL_GamepadDeviceEvent`).
+ struct GamepadDeviceEvent {
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Gamepad sensor update event (`SDL_GamepadSensorEvent`).
+ struct GamepadSensorEvent {
    + data: [f32 x 3]
    + sensor: i32
    + sensor_timestamp: u64
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Gamepad touchpad finger event (`SDL_GamepadTouchpadEvent`).
+ struct GamepadTouchpadEvent {
    + finger: i32
    + pressure: f32
    + timestamp: u64
    + touchpad: i32
    + type: u32
    + which: u32
    + x: f32
    + y: f32
}
```

```js
+ struct GpuBlitInfo {
    + clear_color: FColor
    + cycle: bool
    + destination: GpuBlitRegion
    + filter: i32
    + flip_mode: i32
    + load_op: i32
    + source: GpuBlitRegion
}
```

```js
+ struct GpuBlitRegion {
    + h: u32
    + layer_or_depth_plane: u32
    + mip_level: u32
    + texture: ?ptr
    + w: u32
    + x: u32
    + y: u32
}
```

```js
// GPU buffer (`SDL_GPUBuffer`).
+ class GpuBuffer {
    + handle: ?ptr
    + size: u32

    + get is_valid: bool
    + fn release() void
}
```

```js
+ struct GpuBufferBinding {
    + buffer: ?ptr
    + offset: u32

    // Builds a `GpuBufferBinding` from a safe `GpuBuffer` handle.
    + static fn from(buffer: GpuBuffer, offset: u32 (0)) GpuBufferBinding
}
```

```js
+ struct GpuBufferCreateInfo {
    + props: u32
    + size: u32
    + usage: u32
}
```

```js
+ struct GpuBufferLocation {
    + buffer: ?ptr
    + offset: u32
}
```

```js
+ struct GpuBufferRegion {
    + buffer: ?ptr
    + offset: u32
    + size: u32
}
```

```js
+ struct GpuColorTargetBlendState {
    + alpha_blend_op: i32
    + color_blend_op: i32
    + color_write_mask: u8
    + dst_alpha_blendfactor: i32
    + dst_color_blendfactor: i32
    + enable_blend: bool
    + enable_color_write_mask: bool
    + src_alpha_blendfactor: i32
    + src_color_blendfactor: i32
}
```

```js
+ struct GpuColorTargetDescription {
    + blend_state: GpuColorTargetBlendState
    + format: i32
}
```

```js
+ struct GpuColorTargetInfo {
    + clear_color: FColor
    + cycle: bool
    + cycle_resolve_texture: bool
    + layer_or_depth_plane: u32
    + load_op: i32
    + mip_level: u32
    + resolve_layer: u32
    + resolve_mip_level: u32
    + resolve_texture: ?ptr
    + store_op: i32
    + texture: ?ptr

    // Builds a `GpuColorTargetInfo` targeting an acquired `GpuSwapchainTexture`.
    + static fn from_swapchain(swapchain: GpuSwapchainTexture, load_op: i32 (GPU_LOADOP_CLEAR), store_op: i32 (GPU_STOREOP_STORE), clear_color: FColor (.{ r: 0, g: 0, b: 0, a: 1 }), cycle: bool (false)) GpuColorTargetInfo
    // Builds a `GpuColorTargetInfo` targeting a `GpuTexture` (with optional MSAA resolve texture).
    + static fn from_texture(tex: GpuTexture, load_op: i32 (GPU_LOADOP_CLEAR), store_op: i32 (GPU_STOREOP_STORE), clear_color: FColor (.{ r: 0, g: 0, b: 0, a: 1 }), mip_level: u32 (0), layer_or_depth_plane: u32 (0), cycle: bool (false), resolve_texture: ?GpuTexture (null), resolve_mip_level: u32 (0), resolve_layer: u32 (0), cycle_resolve_texture: bool (false)) GpuColorTargetInfo
}
```

```js
// GPU command buffer (`SDL_GPUCommandBuffer`).
+ class GpuCommandBuffer {
    + handle: ?ptr

    // Acquires the swapchain texture for `window` without blocking (check `.valid` before rendering).
    + fn acquire_swapchain_texture(window: Window) GpuSwapchainTexture !SdlError
    // Begins a compute pass with optional read-write storage texture and buffer bindings.
    + fn begin_compute_pass(textures: local &[GpuStorageTextureReadWriteBinding], buffers: local &[GpuStorageBufferReadWriteBinding]) GpuComputePass !SdlError
    // Begins a copy pass for buffer/texture transfers.
    + fn begin_copy_pass() GpuCopyPass !SdlError
    // Begins a render pass targeting the given color and optional depth-stencil attachments.
    + fn begin_render_pass(color_targets: local &[GpuColorTargetInfo], depth_target: ?local &GpuDepthStencilTargetInfo (null)) GpuRenderPass !SdlError
    // Blits between two textures with optional scaling/filtering.
    + fn blit_texture(info: GpuBlitInfo) void
    // Cancels an unsubmitted command buffer.
    + fn cancel() void !SdlError
    // Generates mipmaps for `texture` (must have `COLOR_TARGET` and `SAMPLER` usage).
    + fn generate_mipmaps(texture: GpuTexture) void
    // Inserts a single debug marker label into the command stream.
    + fn insert_debug_label(text: local &[u8]) void
    + get is_valid: bool
    // Ends the current debug group in the command stream.
    + fn pop_debug_group() void
    // Pushes uniform data to a compute shader slot (0..3).
    + fn push_compute_uniform(slot: u32, data: ptr, length: u32) void
    // Safely pushes a raw byte slice to a compute shader uniform slot (0..3).
    + fn push_compute_uniform_bytes(slot: u32, data: local &[u8]) void
    // Safely pushes a typed uniform struct to a compute shader slot (0..3).
    + fn push_compute_uniform_data[T](slot: u32, data: local &T) void
    // Begins a named debug group in the command stream (pair with `pop_debug_group()`).
    + fn push_debug_group(name: local &[u8]) void
    // Pushes uniform data to a fragment shader slot (0..3).
    + fn push_fragment_uniform(slot: u32, data: ptr, length: u32) void
    // Safely pushes a raw byte slice to a fragment shader uniform slot (0..3).
    + fn push_fragment_uniform_bytes(slot: u32, data: local &[u8]) void
    // Safely pushes a typed uniform struct to a fragment shader slot (0..3).
    + fn push_fragment_uniform_data[T](slot: u32, data: local &T) void
    // Pushes uniform data to a vertex shader slot (0..3).
    + fn push_vertex_uniform(slot: u32, data: ptr, length: u32) void
    // Safely pushes a raw byte slice to a vertex shader uniform slot (0..3).
    + fn push_vertex_uniform_bytes(slot: u32, data: local &[u8]) void
    // Safely pushes a typed uniform struct to a vertex shader slot (0..3).
    + fn push_vertex_uniform_data[T](slot: u32, data: local &T) void
    // Submits the command buffer to the GPU.
    + fn submit() void !SdlError
    // Submits the command buffer and returns a fence to wait on its completion.
    + fn submit_and_acquire_fence() GpuFence !SdlError
    // Waits for and acquires the swapchain texture for `window`.
    + fn wait_and_acquire_swapchain_texture(window: Window) GpuSwapchainTexture !SdlError
}
```

```js
// Active GPU compute pass (`SDL_GPUComputePass`). Call `end()` when finished.
+ class GpuComputePass {
    + handle: ?ptr

    + fn bind_pipeline(pipeline: GpuComputePipeline) void
    // Binds a single texture + sampler pair to a compute shader slot without allocating.
    + fn bind_sampler(slot: u32, texture: GpuTexture, sampler: GpuSampler) void
    + fn bind_samplers(first_slot: u32, bindings: local &[GpuTextureSamplerBinding]) void
    + fn bind_storage_buffers(first_slot: u32, buffers: local &[?ptr]) void
    + fn bind_storage_textures(first_slot: u32, textures: local &[?ptr]) void
    + fn dispatch(groupcount_x: u32, groupcount_y: u32 (1), groupcount_z: u32 (1)) void
    // Dispatches compute workgroups using a `GpuIndirectDispatchCommand` stored in `buffer`.
    + fn dispatch_indirect(buffer: GpuBuffer, offset: u32) void
    + fn end() void
    + get is_valid: bool
}
```

```js
// GPU compute pipeline (`SDL_GPUComputePipeline`).
+ class GpuComputePipeline {
    + handle: ?ptr

    + get is_valid: bool
    + fn release() void
}
```

```js
+ struct GpuComputePipelineCreateInfo {
    + code: ?ptr
    + code_size: uint
    + entrypoint: ?cstring
    + format: u32
    + num_readonly_storage_buffers: u32
    + num_readonly_storage_textures: u32
    + num_readwrite_storage_buffers: u32
    + num_readwrite_storage_textures: u32
    + num_samplers: u32
    + num_uniform_buffers: u32
    + props: u32
    + threadcount_x: u32
    + threadcount_y: u32
    + threadcount_z: u32
}
```

```js
// Active GPU copy pass (`SDL_GPUCopyPass`). Call `end()` when finished.
+ class GpuCopyPass {
    + handle: ?ptr

    // Safe typed helper copying `size` bytes between two GPU buffers.
    + fn copy_buffer(src: GpuBuffer, src_offset: u32, dst: GpuBuffer, dst_offset: u32, size: u32, cycle: bool (false)) void
    + fn copy_buffer_to_buffer(source: GpuBufferLocation, destination: GpuBufferLocation, size: u32, cycle: bool (false)) void
    + fn copy_texture_to_texture(source: GpuTextureLocation, destination: GpuTextureLocation, w: u32, h_size: u32, d: u32 (1), cycle: bool (false)) void
    // Safe typed helper downloading `size` bytes from `src` into a `GPU_TRANSFERBUFFERUSAGE_DOWNLOAD` transfer buffer.
    + fn download_buffer(src: GpuBuffer, src_offset: u32, size: u32, transfer: GpuTransferBuffer, transfer_offset: u32) void
    + fn download_from_buffer(source: GpuBufferRegion, destination: GpuTransferBufferLocation) void
    + fn download_from_texture(source: GpuTextureRegion, destination: GpuTextureTransferInfo) void
    // Safe typed helper downloading a region of `src` into a `GPU_TRANSFERBUFFERUSAGE_DOWNLOAD` transfer buffer.
    + fn download_texture(src: GpuTexture, transfer: GpuTransferBuffer, transfer_offset: u32, w: u32, h_size: u32, d: u32 (1), x: u32 (0), y: u32 (0), z: u32 (0), mip_level: u32 (0), layer: u32 (0), pixels_per_row: u32 (0), rows_per_layer: u32 (0)) void
    + fn end() void
    + get is_valid: bool
    // Safe typed helper uploading `size` bytes from `transfer` into `dst`.
    + fn upload_buffer(transfer: GpuTransferBuffer, transfer_offset: u32, dst: GpuBuffer, dst_offset: u32, size: u32, cycle: bool (false)) void
    // Safe typed helper uploading pixel data from `transfer` into a region of `dst`.
    + fn upload_texture(transfer: GpuTransferBuffer, transfer_offset: u32, dst: GpuTexture, w: u32, h_size: u32, d: u32 (1), x: u32 (0), y: u32 (0), z: u32 (0), mip_level: u32 (0), layer: u32 (0), pixels_per_row: u32 (0), rows_per_layer: u32 (0), cycle: bool (false)) void
    + fn upload_to_buffer(source: GpuTransferBufferLocation, destination: GpuBufferRegion, cycle: bool (false)) void
    + fn upload_to_texture(source: GpuTextureTransferInfo, destination: GpuTextureRegion, cycle: bool (false)) void
}
```

```js
+ struct GpuDepthStencilState {
    + back_stencil_state: GpuStencilOpState
    + compare_mask: u8
    + compare_op: i32
    + enable_depth_test: bool
    + enable_depth_write: bool
    + enable_stencil_test: bool
    + front_stencil_state: GpuStencilOpState
    + write_mask: u8
}
```

```js
+ struct GpuDepthStencilTargetInfo {
    + clear_depth: f32
    + clear_stencil: u8
    + cycle: bool
    + layer: u8
    + load_op: i32
    + mip_level: u8
    + stencil_load_op: i32
    + stencil_store_op: i32
    + store_op: i32
    + texture: ?ptr

    // Builds a `GpuDepthStencilTargetInfo` targeting a depth/stencil `GpuTexture`.
    + static fn from_texture(tex: GpuTexture, clear_depth: f32 (1.0), load_op: i32 (GPU_LOADOP_CLEAR), store_op: i32 (GPU_STOREOP_STORE), stencil_load_op: i32 (GPU_LOADOP_DONT_CARE), stencil_store_op: i32 (GPU_STOREOP_DONT_CARE), cycle: bool (false), clear_stencil: u8 (0), mip_level: u8 (0), layer: u8 (0)) GpuDepthStencilTargetInfo
}
```

```js
// SDL3 GPU device handle (`SDL_GPUDevice`).
+ class GpuDevice {
    + handle: ?ptr

    // Acquires a new command buffer for recording GPU commands.
    + fn acquire_command_buffer() GpuCommandBuffer !SdlError
    // Claims `window` for presentation by this GPU device.
    + fn claim_window(window: Window) void !SdlError
    // Creates a GPU device supporting the specified shader format bitmask (e.g. `GPU_SHADERFORMAT_SPIRV`).
    + static fn create(format_flags: u32, debug_mode: bool (false), name: ?String (null)) GpuDevice !SdlError
    // Creates a GPU buffer (vertex, index, storage, or indirect).
    + fn create_buffer(usage: u32, size: u32) GpuBuffer !SdlError
    // Creates a compute pipeline from raw bytecode (e.g. SPIR-V).
    + fn create_compute_pipeline(code: local &[u8], threadcount_x: u32, threadcount_y: u32 (1), threadcount_z: u32 (1), entrypoint: String ("main"), format: u32 (GPU_SHADERFORMAT_SPIRV), num_samplers: u32 (0), num_readonly_storage_textures: u32 (0), num_readonly_storage_buffers: u32 (0), num_readwrite_storage_textures: u32 (0), num_readwrite_storage_buffers: u32 (0), num_uniform_buffers: u32 (0)) GpuComputePipeline !SdlError
    // Creates a graphics pipeline from `info`.
    + fn create_graphics_pipeline(info: GpuGraphicsPipelineCreateInfo) GpuGraphicsPipeline !SdlError
    // Creates a graphics pipeline from safe Valk slices and shaders (no raw pointers required).
    + fn create_graphics_pipeline_slices(vertex_shader: GpuShader, fragment_shader: GpuShader, color_targets: local &[GpuColorTargetDescription], vertex_buffers: local &[GpuVertexBufferDescription] (.{}), vertex_attributes: local &[GpuVertexAttribute] (.{}), depth_stencil_format: i32 (GPU_TEXTUREFORMAT_INVALID), has_depth_stencil_target: bool (false), primitive_type: i32 (GPU_PRIMITIVETYPE_TRIANGLELIST), rasterizer_state: GpuRasterizerState (.{}), multisample_state: GpuMultisampleState (.{}), depth_stencil_state: GpuDepthStencilState (.{})) GpuGraphicsPipeline !SdlError
    // Creates a GPU texture sampler.
    + fn create_sampler(info: GpuSamplerCreateInfo) GpuSampler !SdlError
    // Creates a GPU shader from raw bytecode (e.g. SPIR-V).
    + fn create_shader(code: local &[u8], stage: i32, entrypoint: String ("main"), format: u32 (GPU_SHADERFORMAT_SPIRV), num_samplers: u32 (0), num_storage_textures: u32 (0), num_storage_buffers: u32 (0), num_uniform_buffers: u32 (0)) GpuShader !SdlError
    // Creates a GPU texture.
    + fn create_texture(info: GpuTextureCreateInfo) GpuTexture !SdlError
    // Creates a CPU-visible transfer buffer for uploads or downloads.
    + fn create_transfer_buffer(size: u32, usage: i32 (GPU_TRANSFERBUFFERUSAGE_UPLOAD)) GpuTransferBuffer !SdlError
    // Creates a GPU device configured via an SDL3 `Properties` group (`PROP_GPU_DEVICE_CREATE_*`).
    + static fn create_with_properties(props: Properties) GpuDevice !SdlError
    // Destroys the GPU device. Safe to call multiple times.
    + fn destroy() void
    // Returns the active GPU driver name (e.g. `"vulkan"`, `"metal"`, `"direct3d12"`).
    + fn driver_name() String
    // Returns `true` if this GPU device has not been destroyed.
    + get is_valid: bool
    // Returns the read-only `SDL_PropertiesID` describing this GPU device, or `0` if destroyed.
    + fn properties() u32
    // Returns the raw `SDL_GPUDevice*` pointer, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Releases `window` from this GPU device.
    + fn release_window(window: Window) void
    // Sets the allowed number of frames in flight (1..3).
    + fn set_allowed_frames_in_flight(frames: u32) void !SdlError
    // Assigns a debug label to `buffer` visible in GPU profilers (RenderDoc, Xcode, PIX).
    + fn set_buffer_name(buffer: GpuBuffer, name: local &[u8]) void
    // Configures swapchain color composition and present mode (e.g. `GPU_PRESENTMODE_MAILBOX` or `VSYNC`).
    + fn set_swapchain_parameters(window: Window, composition: i32, present_mode: i32) void !SdlError
    // Assigns a debug label to `texture` visible in GPU profilers (RenderDoc, Xcode, PIX).
    + fn set_texture_name(texture: GpuTexture, name: local &[u8]) void
    // Returns the shader format flags supported by this device.
    + fn shader_formats() u32
    // Returns whether `present_mode` is supported for `window`.
    + fn supports_present_mode(window: Window, present_mode: i32) bool
    // Checks whether a sample count is supported for a texture format.
    + fn supports_sample_count(format: i32, sample_count: i32) bool
    // Returns whether `composition` (`GPU_SWAPCHAINCOMPOSITION_*`) is supported for `window`.
    + fn supports_swapchain_composition(window: Window, composition: i32) bool
    // Checks whether a texture format is supported for a given type and usage.
    + fn supports_texture_format(format: i32, type: i32, usage: u32) bool
    // Returns the swapchain texture format for a claimed window.
    + fn swapchain_texture_format(window: Window) i32
    // Waits on a single GPU fence.
    + fn wait_fence(fence: GpuFence) void !SdlError
    // Waits on one or all (`wait_all`) of `fences` (zero-alloc for up to 16 fences).
    + fn wait_fences(fences: local &[GpuFence], wait_all: bool (true)) void !SdlError
    // Blocks until a swapchain image becomes available for `window` without acquiring it.
    + fn wait_for_swapchain(window: Window) void !SdlError
    // Blocks until all submitted GPU work on this device has completed.
    + fn wait_idle() void !SdlError
}
```

```js
// GPU fence (`SDL_GPUFence`).
+ class GpuFence {
    + handle: ?ptr

    + fn is_signaled() bool
    + get is_valid: bool
    + fn release() void
}
```

```js
// GPU graphics pipeline (`SDL_GPUGraphicsPipeline`).
+ class GpuGraphicsPipeline {
    + handle: ?ptr

    + get is_valid: bool
    + fn release() void
}
```

```js
+ struct GpuGraphicsPipelineCreateInfo {
    + depth_stencil_state: GpuDepthStencilState
    + fragment_shader: ?ptr
    + multisample_state: GpuMultisampleState
    + primitive_type: i32
    + props: u32
    + rasterizer_state: GpuRasterizerState
    + target_info: GpuGraphicsPipelineTargetInfo
    + vertex_input_state: GpuVertexInputState
    + vertex_shader: ?ptr
}
```

```js
+ struct GpuGraphicsPipelineTargetInfo {
    + color_target_descriptions: ?*[GpuColorTargetDescription]
    + depth_stencil_format: i32
    + has_depth_stencil_target: bool
    + num_color_targets: u32
}
```

```js
+ struct GpuIndexedIndirectDrawCommand {
    + first_index: u32
    + first_instance: u32
    + num_indices: u32
    + num_instances: u32
    + vertex_offset: i32
}
```

```js
+ struct GpuIndirectDispatchCommand {
    + groupcount_x: u32
    + groupcount_y: u32
    + groupcount_z: u32
}
```

```js
+ struct GpuIndirectDrawCommand {
    + first_instance: u32
    + first_vertex: u32
    + num_instances: u32
    + num_vertices: u32
}
```

```js
+ struct GpuMultisampleState {
    + enable_alpha_to_coverage: bool
    + enable_mask: bool
    + sample_count: i32
    + sample_mask: u32
}
```

```js
+ struct GpuRasterizerState {
    + cull_mode: i32
    + depth_bias_clamp: f32
    + depth_bias_constant_factor: f32
    + depth_bias_slope_factor: f32
    + enable_depth_bias: bool
    + enable_depth_clip: bool
    + fill_mode: i32
    + front_face: i32
}
```

```js
// Active GPU render pass (`SDL_GPURenderPass`). Call `end()` when finished.
+ class GpuRenderPass {
    + handle: ?ptr

    // Binds a single texture + sampler pair to a fragment shader slot without allocating.
    + fn bind_fragment_sampler(slot: u32, texture: GpuTexture, sampler: GpuSampler) void
    + fn bind_fragment_samplers(first_slot: u32, bindings: local &[GpuTextureSamplerBinding]) void
    + fn bind_fragment_storage_buffers(first_slot: u32, buffers: local &[?ptr]) void
    + fn bind_fragment_storage_textures(first_slot: u32, textures: local &[?ptr]) void
    + fn bind_index_buffer(binding: GpuBufferBinding, element_size: i32 (GPU_INDEXELEMENTSIZE_32BIT)) void
    // Binds an index buffer from a safe `GpuBuffer` handle.
    + fn bind_index_buffer_from(buffer: GpuBuffer, offset: u32 (0), element_size: i32 (GPU_INDEXELEMENTSIZE_32BIT)) void
    + fn bind_pipeline(pipeline: GpuGraphicsPipeline) void
    // Binds a single vertex buffer at `slot` without allocating.
    + fn bind_vertex_buffer(slot: u32, buffer: GpuBuffer, offset: u32 (0)) void
    + fn bind_vertex_buffers(first_slot: u32, bindings: local &[GpuBufferBinding]) void
    // Binds a single texture + sampler pair to a vertex shader slot without allocating.
    + fn bind_vertex_sampler(slot: u32, texture: GpuTexture, sampler: GpuSampler) void
    + fn bind_vertex_samplers(first_slot: u32, bindings: local &[GpuTextureSamplerBinding]) void
    + fn bind_vertex_storage_buffers(first_slot: u32, buffers: local &[?ptr]) void
    + fn bind_vertex_storage_textures(first_slot: u32, textures: local &[?ptr]) void
    + fn draw(num_vertices: u32, num_instances: u32 (1), first_vertex: u32 (0), first_instance: u32 (0)) void
    + fn draw_indexed(num_indices: u32, num_instances: u32 (1), first_index: u32 (0), vertex_offset: i32 (0), first_instance: u32 (0)) void
    // Issues `draw_count` indexed draw calls sourced from `GpuIndexedIndirectDrawCommand`s in `buffer`.
    + fn draw_indexed_indirect(buffer: GpuBuffer, offset: u32, draw_count: u32) void
    // Issues `draw_count` non-indexed draw calls sourced from `GpuIndirectDrawCommand`s in `buffer`.
    + fn draw_indirect(buffer: GpuBuffer, offset: u32, draw_count: u32) void
    + fn end() void
    + get is_valid: bool
    // Sets constant blend RGBA color used by `GPU_BLENDFACTOR_CONSTANT_COLOR` blend modes.
    + fn set_blend_constants(color: FColor) void
    + fn set_scissor(scissor: Rect) void
    // Sets the stencil reference value for subsequent stencil tests.
    + fn set_stencil_reference(reference: u8) void
    + fn set_viewport(viewport: GpuViewport) void
}
```

```js
// GPU texture sampler (`SDL_GPUSampler`).
+ class GpuSampler {
    + handle: ?ptr

    + get is_valid: bool
    + fn release() void
}
```

```js
+ struct GpuSamplerCreateInfo {
    + address_mode_u: i32
    + address_mode_v: i32
    + address_mode_w: i32
    + compare_op: i32
    + enable_anisotropy: bool
    + enable_compare: bool
    + mag_filter: i32
    + max_anisotropy: f32
    + max_lod: f32
    + min_filter: i32
    + min_lod: f32
    + mip_lod_bias: f32
    + mipmap_mode: i32
    + props: u32
}
```

```js
// GPU shader module (`SDL_GPUShader`).
+ class GpuShader {
    + handle: ?ptr

    + get is_valid: bool
    + fn release() void
}
```

```js
+ struct GpuShaderCreateInfo {
    + code: ?ptr
    + code_size: uint
    + entrypoint: ?cstring
    + format: u32
    + num_samplers: u32
    + num_storage_buffers: u32
    + num_storage_textures: u32
    + num_uniform_buffers: u32
    + props: u32
    + stage: i32
}
```

```js
+ struct GpuStencilOpState {
    + compare_op: i32
    + depth_fail_op: i32
    + fail_op: i32
    + pass_op: i32
}
```

```js
+ struct GpuStorageBufferReadWriteBinding {
    + buffer: ?ptr
    + cycle: bool

    // Builds a `GpuStorageBufferReadWriteBinding` from a safe `GpuBuffer` handle.
    + static fn from(buffer: GpuBuffer, cycle: bool (false)) GpuStorageBufferReadWriteBinding
}
```

```js
+ struct GpuStorageTextureReadWriteBinding {
    + cycle: bool
    + layer: u32
    + mip_level: u32
    + texture: ?ptr

    // Builds a `GpuStorageTextureReadWriteBinding` from a safe `GpuTexture` handle.
    + static fn from(texture: GpuTexture, mip_level: u32 (0), layer: u32 (0), cycle: bool (false)) GpuStorageTextureReadWriteBinding
}
```

```js
// A swapchain texture acquisition result returned by `GpuCommandBuffer.wait_and_acquire_swapchain_texture()`.
+ struct GpuSwapchainTexture {
    + height: u32
    + texture: ?ptr
    + width: u32

    + get valid: bool
}
```

```js
// GPU texture (`SDL_GPUTexture`).
+ class GpuTexture {
    + format: i32
    + handle: ?ptr
    + height: u32
    + levels: u32
    + width: u32

    + get is_valid: bool
    + fn release() void
}
```

```js
+ struct GpuTextureCreateInfo {
    + format: i32
    + height: u32
    + layer_count_or_depth: u32
    + num_levels: u32
    + props: u32
    + sample_count: i32
    + type: i32
    + usage: u32
    + width: u32
}
```

```js
+ struct GpuTextureLocation {
    + layer: u32
    + mip_level: u32
    + texture: ?ptr
    + x: u32
    + y: u32
    + z: u32
}
```

```js
+ struct GpuTextureRegion {
    + d: u32
    + h: u32
    + layer: u32
    + mip_level: u32
    + texture: ?ptr
    + w: u32
    + x: u32
    + y: u32
    + z: u32
}
```

```js
+ struct GpuTextureSamplerBinding {
    + sampler: ?ptr
    + texture: ?ptr

    // Builds a `GpuTextureSamplerBinding` from safe `GpuTexture` and `GpuSampler` handles.
    + static fn from(texture: GpuTexture, sampler: GpuSampler) GpuTextureSamplerBinding
}
```

```js
+ struct GpuTextureTransferInfo {
    + offset: u32
    + pixels_per_row: u32
    + rows_per_layer: u32
    + transfer_buffer: ?ptr
}
```

```js
// GPU transfer buffer (`SDL_GPUTransferBuffer`).
+ class GpuTransferBuffer {
    + handle: ?ptr
    + size: u32

    + get is_valid: bool
    // Maps the transfer buffer into CPU memory and returns its raw pointer.
    + fn map(cycle: bool (false)) ptr !SdlError
    // Maps the transfer buffer and returns a safe `GpuTransferBufferMap` guard with bounds-checked `.bytes()`.
    + fn map_bytes(cycle: bool (false)) GpuTransferBufferMap !SdlError
    // Copies bytes out of a downloaded transfer buffer at `offset` into `dst` (mapping and unmapping automatically).
    + fn read_bytes_into(dst: local mut &[u8], offset: uint (0)) void !SdlError
    // Copies typed elements out of a downloaded transfer buffer at `byte_offset` into `dst`.
    + fn read_slice_into[T](dst: local mut &[T], byte_offset: uint (0)) void !SdlError
    + fn release() void
    // Unmaps a previously mapped transfer buffer.
    + fn unmap() void
    // Copies `src` bytes into the mapped transfer buffer at `offset` (mapping and unmapping automatically).
    + fn write_bytes(src: local &[u8], offset: uint (0), cycle: bool (false)) void !SdlError
    // Copies a typed slice `src` into the mapped transfer buffer at `byte_offset` with bounds checking.
    + fn write_slice[T](src: local &[T], byte_offset: uint (0), cycle: bool (false)) void !SdlError
}
```

```js
+ struct GpuTransferBufferCreateInfo {
    + props: u32
    + size: u32
    + usage: i32
}
```

```js
+ struct GpuTransferBufferLocation {
    + offset: u32
    + transfer_buffer: ?ptr
}
```

```js
// Active CPU mapping guard for a `GpuTransferBuffer`. Call `unmap()` when finished.
+ class GpuTransferBufferMap {
    // Returns a bounds-checked mutable slice over the mapped transfer buffer memory (empty after `unmap()`).
    + fn bytes() local mut &[u8]
    // Returns `true` while this mapping is active.
    + get is_mapped: bool
    // Unmaps the underlying transfer buffer. Safe to call multiple times.
    + fn unmap() void
}
```

```js
+ struct GpuVertexAttribute {
    + buffer_slot: u32
    + format: i32
    + location: u32
    + offset: u32
}
```

```js
+ struct GpuVertexBufferDescription {
    + input_rate: i32
    + instance_step_rate: u32
    + pitch: u32
    + slot: u32
}
```

```js
+ struct GpuVertexInputState {
    + num_vertex_attributes: u32
    + num_vertex_buffers: u32
    + vertex_attributes: ?*[GpuVertexAttribute]
    + vertex_buffer_descriptions: ?*[GpuVertexBufferDescription]
}
```

```js
+ struct GpuViewport {
    + h: f32
    + max_depth: f32
    + min_depth: f32
    + w: f32
    + x: f32
    + y: f32
}
```

```js
// An opened SDL3 haptic / force-feedback device (`SDL_Haptic`). Call `close()` when done.
+ class Haptic {
    // Closes the haptic device. Safe to call multiple times.
    + fn close() void
    // Alias for `close()`.
    + fn destroy() void
    // Returns `true` if this haptic handle is open.
    + get is_valid: bool
    // Returns the haptic device's name, or `""`.
    + fn name() String
    // Opens the haptic device identified by `instance_id`.
    + static fn open(instance_id: u32) Haptic !SdlError
    // Opens the haptic device attached to an opened `Joystick`.
    + static fn open_from_joystick(joystick: Joystick) Haptic !SdlError
    // Opens a haptic device from the system mouse, if supported.
    + static fn open_from_mouse() Haptic !SdlError
    // Returns the raw `SDL_Haptic*` pointer, or `null` if closed.
    + fn raw_handle() ?ptr
    // Initializes the device for simple rumble playback.
    + fn rumble_init() bool
    // Plays simple rumble at `strength` in `[0.0, 1.0]` for `duration_ms` milliseconds.
    + fn rumble_play(strength: f32, duration_ms: u32) bool
    // Stops any active simple rumble playback.
    + fn rumble_stop() bool
    // Returns `true` if simple rumble playback is supported on this device.
    + fn rumble_supported() bool
    // Sets the global autocenter spring strength (`0..100`, `0` disables).
    + fn set_autocenter(autocenter: i32) bool
    // Sets the global gain of the haptic device (`0..100`).
    + fn set_gain(gain: i32) bool
    // Stops all currently playing effects on this device.
    + fn stop_effects() bool
}
```

```js
// Joystick axis motion event (`SDL_JoyAxisEvent`).
+ struct JoyAxisEvent {
    + axis: u8
    + timestamp: u64
    + type: u32
    + value: i16
    + which: u32
}
```

```js
// Joystick trackball motion event (`SDL_JoyBallEvent`).
+ struct JoyBallEvent {
    + ball: u8
    + timestamp: u64
    + type: u32
    + which: u32
    + xrel: i16
    + yrel: i16
}
```

```js
// Joystick battery update event (`SDL_JoyBatteryEvent`).
+ struct JoyBatteryEvent {
    + percent: i32
    + state: i32
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Joystick button press/release event (`SDL_JoyButtonEvent`).
+ struct JoyButtonEvent {
    + button: u8
    + down: bool
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Joystick hotplug/update event (`SDL_JoyDeviceEvent`).
+ struct JoyDeviceEvent {
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Joystick hat switch change event (`SDL_JoyHatEvent`).
+ struct JoyHatEvent {
    + hat: u8
    + timestamp: u64
    + type: u32
    + value: u8
    + which: u32
}
```

```js
// An opened SDL3 raw joystick (`SDL_Joystick`). Call `close()` when done.
+ class Joystick {
    // Closes the joystick if owned. Safe to call multiple times.
    + fn close() void
    // Returns `true` if the joystick is still connected.
    + fn connected() bool
    // Alias for `close()`.
    + fn destroy() void
    // Returns the current value of `axis` in `[-32768, 32767]`.
    + fn get_axis(axis: i32) i16
    // Returns `true` if `button` is currently pressed.
    + fn get_button(button: i32) bool
    // Returns the `HAT_*` bitmask for POV `hat`.
    + fn get_hat(hat: i32) u8
    // Returns the joystick's instance ID, or `0` if closed.
    + fn id() u32
    // Returns `true` if this joystick handle is valid.
    + get is_valid: bool
    // Returns the joystick's human-readable name, or `""`.
    + fn name() String
    // Returns the number of analog axes on this joystick.
    + fn num_axes() i32
    // Returns the number of trackballs on this joystick.
    + fn num_balls() i32
    // Returns the number of buttons on this joystick.
    + fn num_buttons() i32
    // Returns the number of POV hats on this joystick.
    + fn num_hats() i32
    // Opens the joystick identified by `instance_id`.
    + static fn open(instance_id: u32) Joystick !SdlError
    // Returns `(power_state, battery_percent)` for this joystick (`percent` is `-1` if unknown).
    + fn power_info() (PowerState, i32)
    // Returns the raw `SDL_Joystick*` pointer, or `null` if closed.
    + fn raw_handle() ?ptr
    // Starts a rumble effect on the joystick motors for `duration_ms` milliseconds.
    + fn rumble(low_frequency: u16, high_frequency: u16, duration_ms: u32) bool
    // Starts a rumble effect on the joystick's left/right triggers for `duration_ms` milliseconds.
    + fn rumble_triggers(left: u16, right: u16, duration_ms: u32) bool
    // Sets the RGB LED color on the joystick, if supported.
    + fn set_led(r: u8, g: u8, b: u8) bool
}
```

```js
// Keyboard device hotplug event (`SDL_KeyboardDeviceEvent`).
+ struct KeyboardDeviceEvent {
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Keyboard press/release event (`SDL_KeyboardEvent`).
+ struct KeyboardEvent {
    + down: bool
    + key: u32
    + mod: u16
    + raw: u16
    + repeat: bool
    + scancode: u32
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
}
```

```js
// User locale entry returned by `get_preferred_locales()`.
+ struct Locale {
    + country: ?String
    + language: String
}
```

```js
// Button definition for `show_message_box()`.
+ struct MessageBoxButton {
    + button_id: i32
    + flags: u32
    + text: String
}
```

```js
// Mouse button press/release event (`SDL_MouseButtonEvent`). Coordinates are in logical window coordinates.
+ struct MouseButtonEvent {
    + button: u8
    + clicks: u8
    + down: bool
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
    + x: f32
    + y: f32
}
```

```js
// Mouse device hotplug event (`SDL_MouseDeviceEvent`).
+ struct MouseDeviceEvent {
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Mouse pointer motion event (`SDL_MouseMotionEvent`). Coordinates are in logical window coordinates.
+ struct MouseMotionEvent {
    + state: u32
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
    + x: f32
    + xrel: f32
    + y: f32
    + yrel: f32
}
```

```js
// Mouse wheel scroll event (`SDL_MouseWheelEvent`).
+ struct MouseWheelEvent {
    + direction: u32
    + integer_x: i32
    + integer_y: i32
    + mouse_x: f32
    + mouse_y: f32
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
    + x: f32
    + y: f32
}
```

```js
// Integer 2D point (`SDL_Point`).
+ struct Point {
    + x: i32
    + y: i32
}
```

```js
// Power/battery state snapshot returned by `get_power_info()`.
+ struct PowerInfo {
    + percent: i32
    + seconds: i32
    + state: PowerState
}
```

```js
// A typed SDL3 property group (`SDL_PropertiesID`). Call `destroy()` when done.
+ class Properties {
    // Removes `name` from this property group.
    + fn clear(name: local &[u8]) bool
    // Creates a new empty property group.
    + static fn create() Properties !SdlError
    // Destroys this property group if owned. Safe to call multiple times.
    + fn destroy() void
    // Returns a boolean property value, or `default_value` if unset.
    + fn get_boolean(name: local &[u8], default_value: bool (false)) bool
    // Returns a 32-bit floating-point property value, or `default_value` if unset.
    + fn get_float(name: local &[u8], default_value: f32 (0.0)) f32
    // Returns a 64-bit integer property value, or `default_value` if unset.
    + fn get_number(name: local &[u8], default_value: i64 (0)) i64
    // Returns a raw pointer property value, or `default_value` if unset.
    + fn get_pointer(name: local &[u8], default_value: ?ptr (null)) ?ptr
    // Returns a string property value, or `default_value` if unset.
    + fn get_string(name: local &[u8], default_value: String ("")) String
    // Returns a non-owning wrapper around SDL3's global property group.
    + static fn global_properties() Properties
    // Returns `true` if `name` exists in this property group.
    + fn has(name: local &[u8]) bool
    // Returns the raw `SDL_PropertiesID`, or `0` if destroyed.
    + fn id() u32
    // Returns `true` if this property group ID is valid.
    + get is_valid: bool
    // Sets a boolean property value.
    + fn set_boolean(name: local &[u8], value: bool) bool
    // Sets a 32-bit floating-point property value.
    + fn set_float(name: local &[u8], value: f32) bool
    // Sets a 64-bit integer property value.
    + fn set_number(name: local &[u8], value: i64) bool
    // Sets a raw pointer property value (for FFI / native handles).
    + fn set_pointer(name: local &[u8], value: ?ptr) bool
    // Sets a string property value.
    + fn set_string(name: local &[u8], value: ?local &[u8]) bool
}
```

```js
// Integer rectangle in screen or pixel coordinates (`SDL_Rect`).
+ struct Rect {
    + h: i32
    + w: i32
    + x: i32
    + y: i32

    // Converts this integer rectangle to a floating-point `FRect`.
    + fn to_frect() FRect
}
```

```js
// An SDL3 2D renderer (D3D11/12 on Windows, Metal on macOS, Vulkan/OpenGL/software on Linux). Call `destroy()` when done (before destroying the parent `Window`).
+ class Renderer {
    // Clears the current render target using the active draw color.
    + fn clear() bool
    // Converts pointer coordinates inside `event` in-place from window coordinates to renderer coordinates.
    + fn convert_event_to_render_coordinates(event: local mut &Event) bool
    // Converts window logical coordinates `(window_x, window_y)` into renderer coordinates.
    + fn coordinates_from_window(window_x: f32, window_y: f32) (f32, f32)
    // Converts renderer coordinates `(x, y)` back into window logical coordinates.
    + fn coordinates_to_window(x: f32, y: f32) (f32, f32)
    // Creates a 2D renderer for `window`. Pass `driver` (e.g. `"software"`, `"vulkan"`) or `""` for default.
    + static fn create(window: Window, driver: String ("")) Renderer !SdlError
    // Creates a headless software 2D renderer targeting an existing CPU `Surface`.
    + static fn create_software(surface: Surface) Renderer !SdlError
    // Creates a GPU texture with the given pixel format, access mode, and dimensions.
    + fn create_texture(format: u32, access: TextureAccess, w: i32, h: i32) Texture !SdlError
    // Creates a GPU texture initialized from an existing CPU `Surface`.
    + fn create_texture_from_surface(surface: Surface) Texture !SdlError
    // Creates a 2D renderer configured with an SDL3 `Properties` group.
    + static fn create_with_properties(props: Properties) Renderer !SdlError
    // Draws built-in 8x8 pixel debug ASCII text at `(x, y)` using the current draw color (zero-alloc for < 512 bytes).
    + fn debug_text(x: f32, y: f32, text: local &[u8]) bool
    // Destroys the renderer and frees its GPU resources. Safe to call multiple times.
    + fn destroy() void
    // Draws a line segment between `(x1, y1)` and `(x2, y2)`.
    + fn draw_line(x1: f32, y1: f32, x2: f32, y2: f32) bool
    // Draws a connected polyline through `points` in a single SDL3 call.
    + fn draw_lines(points: local &[FPoint]) bool
    // Draws a single point at `(x, y)`.
    + fn draw_point(x: f32, y: f32) bool
    // Draws a batch of points in a single SDL3 call.
    + fn draw_points(points: local &[FPoint]) bool
    // Draws the outline of a single rectangle with the current draw color.
    + fn draw_rect(rect: FRect) bool
    // Draws the outlines of a batch of rectangles in a single SDL3 call.
    + fn draw_rects(rects: local &[FRect]) bool
    // Fills a single rectangle with the current draw color.
    + fn fill_rect(rect: FRect) bool
    // Fills a batch of rectangles in a single SDL3 call (zero extra allocations).
    + fn fill_rects(rects: local &[FRect]) bool
    // Flushes any batched rendering commands to the underlying graphics API without presenting.
    + fn flush() bool
    // Renders indexed or non-indexed triangle geometry with optional texture mapping.
    + fn geometry(vertices: local &[Vertex], indices: local &[i32] ([i32]{}), texture: ?Texture (null)) bool
    // Returns the active clipping rectangle, or `null` if clipping is disabled.
    + fn get_clip_rect() ?Rect
    // Returns the current HDR color multiplier.
    + fn get_color_scale() f32
    // Returns `(width, height)` of the current render target or backbuffer accounting for logical presentation.
    + fn get_current_output_size() (i32, i32)
    // Returns the default `ScaleMode` for newly created textures on this renderer.
    + fn get_default_texture_scale_mode() ScaleMode
    // Returns the active blend mode (`BLENDMODE_*`) for primitive drawing.
    + fn get_draw_blend_mode() u32
    // Returns the current 8-bit `(r, g, b, a)` drawing color.
    + fn get_draw_color() (u8, u8, u8, u8)
    // Returns the current floating-point `(r, g, b, a)` drawing color.
    + fn get_draw_color_float() (f32, f32, f32, f32)
    // Returns `(w, h, mode)` of the active logical presentation configuration.
    + fn get_logical_presentation() (i32, i32, LogicalPresentation)
    // Returns the destination rectangle occupied by logical presentation within the output viewport.
    + fn get_logical_presentation_rect() FRect
    // Returns `(width, height)` of the current rendering output in pixels.
    + fn get_output_size() (i32, i32)
    // Returns the safe rendering area rectangle, or `null` on error.
    + fn get_safe_area() ?Rect
    // Returns the current `(scale_x, scale_y)` drawing scale factors.
    + fn get_scale() (f32, f32)
    // Returns the currently bound target `Texture`, or `null` when rendering to the default window target.
    + fn get_target() ?Texture
    // Returns the current rendering viewport rectangle.
    + fn get_viewport() Rect
    // Returns the currently configured vertical sync mode.
    + fn get_vsync() i32
    // Returns a non-owning handle to the `Window` associated with this renderer, or `null` (e.g. software renderer).
    + fn get_window() ?Window
    // Returns `true` if this renderer has not been destroyed.
    + get is_valid: bool
    // Returns the active renderer backend name (e.g. `"opengl"`, `"vulkan"`, `"metal"`, `"software"`).
    + fn name() String
    // Presents the backbuffer to the window.
    + fn present() bool
    // Returns the raw `SDL_Renderer*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Reads pixels from the current render target into a newly allocated `Surface`.
    + fn read_pixels(rect: ?Rect (null)) Surface !SdlError
    // Reads pixels from the current render target as tightly packed `PIXELFORMAT_RGBA32` bytes into caller-provided `out` without retaining temporary surfaces.
    + fn read_pixels_rgba_into(out: local mut &[u8], rect: ?Rect (null)) (i32, i32) !SdlError
    // Copies a portion (or all) of `texture` to the current render target.
    + fn render_texture(texture: Texture, src: ?FRect (null), dst: ?FRect (null)) bool
    // Renders `texture` using 9-slice scaling (preserving corner sizes while stretching edges and center).
    + fn render_texture_9grid(texture: Texture, src: ?FRect (null), left_width: f32 (0), right_width: f32 (0), top_height: f32 (0), bottom_height: f32 (0), scale: f32 (1.0), dst: ?FRect (null)) bool
    // Renders `texture` mapped onto an affine parallelogram defined by `(origin, right, down)` corner points.
    + fn render_texture_affine(texture: Texture, src: ?FRect (null), origin: ?FPoint (null), right: ?FPoint (null), down: ?FPoint (null)) bool
    // Copies `texture` with clockwise rotation (`angle` in degrees), optional pivot `center`, and `flip`.
    + fn render_texture_rotated(texture: Texture, src: ?FRect (null), dst: ?FRect (null), angle: f64 (0.0), center: ?FPoint (null), flip: FlipMode (.none)) bool
    // Tiles a portion of `texture` across `dst` scaled by `scale`.
    + fn render_texture_tiled(texture: Texture, src: ?FRect (null), scale: f32 (1.0), dst: ?FRect (null)) bool
    // Sets or clears (`null`) the clipping rectangle for subsequent draw calls.
    + fn set_clip_rect(rect: ?Rect) bool
    // Sets the HDR color multiplier applied to render operations.
    + fn set_color_scale(scale: f32) bool
    // Sets the default `ScaleMode` used by newly created textures on this renderer.
    + fn set_default_texture_scale_mode(mode: ScaleMode) bool
    // Sets the blend mode (`BLENDMODE_*`) for primitive drawing operations.
    + fn set_draw_blend_mode(mode: u32) bool
    // Sets the 8-bit RGBA drawing color for `clear()`, `fill_rect()`, `draw_line()`, etc.
    + fn set_draw_color(r: u8, g: u8, b: u8, a: u8 (255)) bool
    // Sets the floating-point RGBA drawing color (components typically in `[0.0, 1.0]`).
    + fn set_draw_color_float(r: f32, g: f32, b: f32, a: f32 (1.0)) bool
    // Configures resolution-independent logical presentation `(w, h)` using `mode`.
    + fn set_logical_presentation(w: i32, h: i32, mode: LogicalPresentation) bool
    // Sets the horizontal and vertical drawing scale factors.
    + fn set_scale(sx: f32, sy: f32) bool
    // Sets the active render target to a `TextureAccess.target` texture, or `null` for the default window target.
    + fn set_target(texture: ?Texture) bool
    // Sets or resets (`null`) the rendering viewport rectangle.
    + fn set_viewport(rect: ?Rect) bool
    // Configures vertical sync (`1` for every vblank, `RENDERER_VSYNC_DISABLED`, or `RENDERER_VSYNC_ADAPTIVE`).
    + fn set_vsync(vsync: i32) bool
}
```

```js
// Error returned when an SDL3 call fails.
+ union SdlError {
    failed(String)

    // Returns the underlying SDL3 error message.
    + get message: String
    // Formats the error as a string.
    + fn to_string() String
}
```

```js
// An opened SDL3 hardware sensor (`SDL_Sensor`), e.g. accelerometer or gyroscope. Call `close()` when done.
+ class Sensor {
    // Closes the sensor. Safe to call multiple times.
    + fn close() void
    // Alias for `close()`.
    + fn destroy() void
    // Reads the latest sensor values directly into `out` (typically 3 floats for accel/gyro) without allocating.
    + fn get_data(out: local mut &[f32]) bool
    // Returns the sensor's instance ID, or `0` if closed.
    + fn id() u32
    // Returns `true` if this sensor handle is open.
    + get is_valid: bool
    // Returns the sensor's human-readable name, or `""`.
    + fn name() String
    // Opens the sensor identified by `instance_id`.
    + static fn open(instance_id: u32) Sensor !SdlError
    // Returns the raw `SDL_Sensor*` pointer, or `null` if closed.
    + fn raw_handle() ?ptr
    // Returns the physical `SensorType`.
    + fn type() SensorType
}
```

```js
// Physical sensor update event (`SDL_SensorEvent`).
+ struct SensorEvent {
    + data: [f32 x 6]
    + sensor_timestamp: u64
    + timestamp: u64
    + type: u32
    + which: u32
}
```

```js
// Abstract SDL3 title, user, or filesystem storage container (`SDL_Storage`). Call `close()` when done.
+ class Storage {
    // Closes the storage container. Safe to call multiple times.
    + fn close() bool
    // Copies a file from `old_path` to `new_path`.
    + fn copy_file(old_path: local &[u8], new_path: local &[u8]) bool
    // Creates a directory at `path` within writable storage.
    + fn create_directory(path: local &[u8]) bool
    // Alias for `close()`.
    + fn destroy() void
    // Returns the byte length of `path` within storage, or `null` if not found.
    + fn file_size(path: local &[u8]) ?u64
    // Returns `true` if this storage handle is open.
    + get is_valid: bool
    // Opens a local filesystem directory as an `Storage` container.
    + static fn open_file(path: local &[u8]) Storage !SdlError
    // Opens read-only application title/asset storage (optionally overridden by `override_path`).
    + static fn open_title(override_path: ?local &[u8] (null), props: ?Properties (null)) Storage !SdlError
    // Opens writable user save-data storage for `(org, app)`.
    + static fn open_user(org: local &[u8], app: local &[u8], props: ?Properties (null)) Storage !SdlError
    // Returns the raw `SDL_Storage*` pointer, or `null` if closed.
    + fn raw_handle() ?ptr
    // Reads the entire file at `path` into a newly allocated byte slice.
    + fn read_file(path: local &[u8]) &[u8] !SdlError
    // Reads the file at `path` directly into `out`. Throws `SdlError` if the file is missing or `out` is too small.
    + fn read_file_into(path: local &[u8], out: local mut &[u8]) uint !SdlError
    // Returns `true` when the storage container is ready for I/O.
    + fn ready() bool
    // Removes a file or empty directory at `path`.
    + fn remove_path(path: local &[u8]) bool
    // Renames `old_path` to `new_path`.
    + fn rename_path(old_path: local &[u8], new_path: local &[u8]) bool
    // Returns the estimated free bytes remaining in storage.
    + fn space_remaining() u64
    // Writes `data` synchronously to `path` within storage.
    + fn write_file(path: local &[u8], data: local &[u8]) bool
}
```

```js
// A CPU-memory pixel buffer (`SDL_Surface`). Call `destroy()` when done.
+ class Surface {
    // Returns the current alpha modulation (`0..255`) of this surface.
    + fn alpha_mod() u8
    // Returns the blend mode (`BLENDMODE_*`) of this surface.
    + fn blend_mode() u32
    // Blits a region of this surface onto `dst` at `dst_rect` (1:1 copy with blending).
    + fn blit(dst: Surface, src_rect: ?Rect (null), dst_rect: ?Rect (null)) bool
    // Blits this surface onto `dst` using 9-slice scaling.
    + fn blit_9grid(dst: Surface, left_width: i32, right_width: i32, top_height: i32, bottom_height: i32, scale: f32 (1.0), scale_mode: ScaleMode (.linear), src_rect: ?Rect (null), dst_rect: ?Rect (null)) bool
    // Blits a region of this surface onto `dst` with scaling using `scale_mode`.
    + fn blit_scaled(dst: Surface, src_rect: ?Rect (null), dst_rect: ?Rect (null), scale_mode: ScaleMode (.linear)) bool
    // Blits a tiled region of this surface onto `dst`.
    + fn blit_tiled(dst: Surface, src_rect: ?Rect (null), dst_rect: ?Rect (null)) bool
    // Clears the entire surface to normalized floating-point RGBA color `(r, g, b, a)`.
    + fn clear(r: f32, g: f32, b: f32, a: f32 (1.0)) bool
    // Returns the clipping rectangle of this surface.
    + fn clip_rect() Rect
    // Returns the active color key pixel value, or `null` if unset.
    + fn color_key() ?u32
    // Returns the current `(r, g, b)` color modulation of this surface.
    + fn color_mod() (u8, u8, u8)
    // Returns a new `Surface` converted to `format`. Caller must `destroy()` the returned surface.
    + fn convert(format: u32) Surface !SdlError
    // Copies the surface's pixel rows tightly into caller-provided `out` without allocating.
    + fn copy_pixels_into(out: local mut &[u8]) uint !SdlError
    // Creates a new zero-initialized surface with the given dimensions and pixel format.
    + static fn create(width: i32, height: i32, format: u32 (PIXELFORMAT_RGBA32)) Surface !SdlError
    // Releases the underlying `SDL_Surface` if owned. Safe to call multiple times.
    + fn destroy() void
    // Returns a newly allocated copy of this surface. Caller must `destroy()` the returned surface.
    + fn duplicate() Surface !SdlError
    // Fills `rect` (or the entire surface if `null`) with packed pixel `color` (from `map_rgba()`).
    + fn fill_rect(rect: ?Rect, color: u32) bool
    // Fills a batch of rectangles with packed pixel `color`.
    + fn fill_rects(rects: local &[Rect], color: u32) bool
    // Flips this surface in-place horizontally, vertically, or both.
    + fn flip(mode: FlipMode) bool
    // SDL3 pixel format constant, or `0` if destroyed.
    + get format: u32
    // Loads a Windows BMP image directly from in-memory `bytes` into a new `Surface`.
    + static fn from_bmp_bytes(bytes: local &[u8]) Surface !SdlError
    // Creates an SDL-owned `PIXELFORMAT_RGBA32` surface initialized by copying `rgba` bytes.
    + static fn from_rgba(width: i32, height: i32, rgba: local &[u8]) Surface !SdlError
    // Returns `true` if this surface has an active color key.
    + fn has_color_key() bool
    // Returns `true` if this surface is currently RLE-accelerated.
    + fn has_rle() bool
    // Surface height in pixels, or `0` if destroyed.
    + get height: i32
    // Returns `true` if this surface has not been destroyed.
    + get is_valid: bool
    // Loads a Windows BMP image from `path` into a new `Surface`.
    + static fn load_bmp(path: String) Surface !SdlError
    // Locks the surface for direct zero-copy CPU pixel access.
    + fn lock() SurfaceLock !SdlError
    // Maps an 8-bit `(r, g, b, a)` color to a packed pixel value in this surface's pixel format.
    + fn map_rgba(r: u8, g: u8, b: u8, a: u8 (255)) u32
    // Row stride in bytes, or `0` if destroyed.
    + get pitch: i32
    // Returns the raw `SDL_Surface*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Reads the 8-bit RGBA color at `(x, y)`, or returns `null` if out of bounds.
    + fn read_pixel(x: i32, y: i32) ?Color
    // Saves this surface to `path` as a BMP image.
    + fn save_bmp(path: String) bool
    // Returns a new surface resized to `(width, height)` using `scale_mode`.
    + fn scale(width: i32, height: i32, scale_mode: ScaleMode (.linear)) Surface !SdlError
    // Sets the alpha multiplier (`0..255`) used when blitting this surface.
    + fn set_alpha_mod(alpha: u8) bool
    // Sets the blend mode (`BLENDMODE_*`) used when blitting this surface.
    + fn set_blend_mode(mode: u32) bool
    // Sets or clears (`null`) the clipping rectangle for blits onto this surface.
    + fn set_clip_rect(rect: ?Rect) bool
    // Enables or disables a transparent color key (`key` from `map_rgba()`).
    + fn set_color_key(enabled: bool, key: u32) bool
    // Sets the RGB color multiplier (`0..255`) used when blitting this surface.
    + fn set_color_mod(r: u8, g: u8, b: u8) bool
    // Enables or disables RLE acceleration for blitting.
    + fn set_rle(enabled: bool) bool
    // Surface width in pixels, or `0` if destroyed.
    + get width: i32
    // Writes an 8-bit RGBA pixel at `(x, y)`.
    + fn write_pixel(x: i32, y: i32, r: u8, g: u8, b: u8, a: u8 (255)) bool
}
```

```js
// C-ABI prefix of `SDL_Surface`. Prefer using the safe `Surface` class over reading raw pointers.
+ struct SurfaceHeader {
    + flags: u32
    + format: u32
    + h: i32
    + pitch: i32
    + pixels: ?ptr
    + w: i32
}
```

```js
// Active pixel lock on a `Surface`, providing zero-copy mutable access to pixel memory.
+ class SurfaceLock {
    // Surface height in pixels.
    + get height: i32
    // Returns `true` while the surface remains locked.
    + get is_locked: bool
    // Row stride in bytes.
    + get pitch: i32
    // Returns a bounds-checked mutable slice over the locked surface pixel buffer.
    + fn pixels() local mut &[u8]
    // Releases the lock on the underlying surface. Safe to call multiple times.
    + fn unlock() void
    // Surface width in pixels.
    + get width: i32
}
```

```js
// IME text composition event (`SDL_TextEditingEvent`).
+ struct TextEditingEvent {
    + length: i32
    + start: i32
    + timestamp: u64
    + type: u32
    + window_id: u32

    // Copies the UTF-8 composition text into a managed Valk `String`.
    + get text: String
    // Zero-copy UTF-8 byte view of the composition text (valid until the next event pump).
    + fn text_bytes() local &[u8]
}
```

```js
// UTF-8 text input event (`SDL_TextInputEvent`).
+ struct TextInputEvent {
    + timestamp: u64
    + type: u32
    + window_id: u32

    // Copies the UTF-8 text payload into a managed Valk `String`.
    + get text: String
    // Zero-copy UTF-8 byte view of the text payload (valid until the next event pump).
    + fn text_bytes() local &[u8]
}
```

```js
// An SDL3 GPU texture owned by a `Renderer`. Call `destroy()` when done.
+ class Texture {
    // Returns the current alpha modulation value (`0..255`) for this texture.
    + fn alpha_mod() u8
    // Returns the current floating-point alpha modulation value for this texture.
    + fn alpha_mod_float() f32
    // Returns the current blend mode (`BLENDMODE_*`) of this texture.
    + fn blend_mode() u32
    // Returns the current `(r, g, b)` color modulation values for this texture.
    + fn color_mod() (u8, u8, u8)
    // Returns the current floating-point `(r, g, b)` color modulation values for this texture.
    + fn color_mod_float() (f32, f32, f32)
    // Destroys the texture and frees its GPU memory. Safe to call multiple times.
    + fn destroy() void
    // Texture pixel format constant (read-only).
    + get format: u32
    // Texture height in pixels (read-only).
    + get height: i32
    // Returns `true` if this texture has not been destroyed.
    + get is_valid: bool
    // Locks a streaming texture (`TextureAccess.streaming`) for zero-copy write access.
    + fn lock(rect: ?Rect (null)) TextureLock !SdlError
    // Returns the raw `SDL_Texture*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Returns the current sampling filter (`ScaleMode`) of this texture.
    + fn scale_mode() ScaleMode
    // Sets an additional alpha multiplier (`0..255`) applied when rendering this texture.
    + fn set_alpha_mod(alpha: u8) bool
    // Sets a floating-point alpha multiplier (`0.0..1.0`).
    + fn set_alpha_mod_float(alpha: f32) bool
    // Sets the blend mode (`BLENDMODE_*`) used when rendering this texture.
    + fn set_blend_mode(mode: u32) bool
    // Sets an additional RGB color multiplier (`0..255`) applied when rendering this texture.
    + fn set_color_mod(r: u8, g: u8, b: u8) bool
    // Sets a floating-point RGB color multiplier (supports HDR values > `1.0`).
    + fn set_color_mod_float(r: f32, g: f32, b: f32) bool
    // Sets the sampling filter (`ScaleMode.nearest`, `.linear`, or `.pixelart`) for this texture.
    + fn set_scale_mode(mode: ScaleMode) bool
    // Queries the texture's `(width, height)` in floating-point pixels from SDL3.
    + fn size() (f32, f32)
    // Unlocks a previously locked texture. Prefer calling `unlock()` on the `TextureLock` guard.
    + fn unlock() void
    // Uploads CPU pixel data into the texture (or a sub-region specified by `rect`).
    + fn update(pixels: local &[u8], pitch: i32, rect: ?Rect (null)) bool
    // Texture width in pixels (read-only).
    + get width: i32
}
```

```js
// Active pixel lock on a streaming `Texture`, providing zero-copy write-only access to GPU staging memory.
+ class TextureLock {
    // Locked region height in pixels.
    + get height: i32
    // Returns `true` while the texture remains locked.
    + get is_locked: bool
    // Row stride in bytes for the locked texture region.
    + get pitch: i32
    // Returns a bounds-checked mutable slice over the locked pixel memory (`height * pitch` bytes).
    + fn pixels() local mut &[u8]
    // Unlocks the texture and commits written pixels to the GPU. Safe to call multiple times.
    + fn unlock() void
    // Locked region width in pixels.
    + get width: i32
}
```

```js
// Touch finger press/motion/release event (`SDL_TouchFingerEvent`).
+ struct TouchFingerEvent {
    + dx: f32
    + dy: f32
    + finger_id: u64
    + pressure: f32
    + timestamp: u64
    + touch_id: u64
    + type: u32
    + window_id: u32
    + x: f32
    + y: f32
}
```

```js
// Gamepad touchpad finger snapshot returned by `Gamepad.get_touchpad_finger()`.
+ struct TouchpadFingerState {
    + down: bool
    + pressure: f32
    + x: f32
    + y: f32
}
```

```js
// An OS system tray / status bar icon (`SDL_Tray`). Call `destroy()` when done.
+ class Tray {
    // Creates a new system tray icon with an optional `Surface` icon and hover `tooltip`.
    + static fn create(icon: ?Surface (null), tooltip: String ("")) Tray !SdlError
    // Creates the top-level popup menu attached to this tray icon.
    + fn create_menu() TrayMenu !SdlError
    // Destroys the tray icon and releases all registered menu entry callbacks. Safe to call twice.
    + fn destroy() void
    // Returns the existing top-level popup menu attached to this tray icon, or `null` if none.
    + fn get_menu() ?TrayMenu
    // Returns `true` if this tray icon has not been destroyed.
    + get is_valid: bool
    // Returns the raw `SDL_Tray*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Updates the tray icon image (pass `null` to clear).
    + fn set_icon(icon: ?Surface) void
    // Updates the hover tooltip text.
    + fn set_tooltip(tooltip: String) void
}
```

```js
// An individual entry inside a `TrayMenu` (`SDL_TrayEntry`).
+ class TrayEntry {
    // Returns whether a `TRAYENTRY_CHECKBOX` entry is checked.
    + fn checked() bool
    // Creates a submenu attached to a `TRAYENTRY_SUBMENU` entry.
    + fn create_submenu() TrayMenu !SdlError
    // Returns `true` if this entry is enabled.
    + fn enabled() bool
    // Returns the existing submenu attached to this entry, or `null` if none.
    + fn get_submenu() ?TrayMenu
    // Returns `true` if this entry handle is non-null.
    + get is_valid: bool
    // Returns the entry's current text label, or `""` for separators.
    + fn label() String
    // Returns the raw `SDL_TrayEntry*` pointer, or `null` if removed.
    + fn raw_handle() ?ptr
    // Removes this entry from its parent menu and clears its callback.
    + fn remove() void
    // Sets or clears (`null`) the click handler invoked when this entry is activated.
    + fn set_callback(callback: ?fn()()) void
    // Sets the checked state of a `TRAYENTRY_CHECKBOX` entry.
    + fn set_checked(checked: bool) void
    // Enables or disables interaction with this entry.
    + fn set_enabled(enabled: bool) void
    // Updates the entry's displayed text label.
    + fn set_label(label: String) void
}
```

```js
// A menu attached to a `Tray` icon or submenu `TrayEntry` (`SDL_TrayMenu`).
+ class TrayMenu {
    // Inserts a menu entry at `pos` (`-1` appends to the end) with `TRAYENTRY_*` flags.
    + fn insert_entry(label: String, flags: u32 (TRAYENTRY_BUTTON), pos: i32 (-1)) TrayEntry !SdlError
    // Inserts a visual separator line at `pos` (`-1` appends to the end).
    + fn insert_separator(pos: i32 (-1)) TrayEntry !SdlError
    // Returns `true` if this menu handle is non-null.
    + get is_valid: bool
    // Returns the raw `SDL_TrayMenu*` pointer, or `null`.
    + fn raw_handle() ?ptr
}
```

```js
// User-defined application event (`SDL_UserEvent`), pushed via `push_event()`.
+ struct UserEvent {
    + code: i32
    + data1: uint
    + data2: uint
    + timestamp: u64
    + type: u32
    + window_id: u32
}
```

```js
// Geometry vertex used by `Renderer.geometry()` (`SDL_Vertex`).
+ struct Vertex {
    + color: FColor
    + position: FPoint
    + tex_coord: FPoint
}
```

```js
// Loaded WAV audio buffer returned by `load_wav()` / `load_wav_bytes()`.
+ struct WavData {
    + data: &[u8]
    + spec: AudioSpec
}
```

```js
// An SDL3 OS window. Call `destroy()` when done.
+ class Window {
    // Returns `(min_aspect, max_aspect)` configured for this window.
    + fn aspect_ratio() (f32, f32)
    // Returns `(top, left, bottom, right)` decoration border sizes in logical coordinates, or `null` if unavailable.
    + fn borders_size() ?(i32, i32, i32, i32)
    // Dismisses any in-progress IME composition text for this window.
    + fn clear_composition() bool
    // Creates a new window with the given title, logical size `(width, height)`, and `WINDOW_*` flags.
    + static fn create(title: String, width: i32, height: i32, flags: u64 (0)) Window !SdlError
    // Creates a tooltip or popup menu child window positioned relative to `this`.
    + fn create_popup(offset_x: i32, offset_y: i32, width: i32, height: i32, flags: u64 (WINDOW_POPUP_MENU)) Window !SdlError
    // Creates a new window configured with an SDL3 `Properties` group.
    + static fn create_with_properties(props: Properties) Window !SdlError
    // Creates a window and its attached 2D `Renderer` in a single SDL3 call.
    + static fn create_with_renderer(title: String, width: i32, height: i32, flags: u64 (0)) (Window, Renderer) !SdlError
    // Destroys the window if owned and releases any registered hit-test callback. Safe to call twice.
    + fn destroy() void
    // Returns the display ID containing the center of this window.
    + fn display_id() u32
    // Returns the content display scale factor (e.g. `2.0` on a 200% HiDPI display).
    + fn display_scale() f32
    // Returns the window's `WINDOW_*` flags bitmask.
    + fn flags() u64
    // Requests user attention by flashing the window's taskbar/dock icon.
    + fn flash(operation: FlashOperation) bool
    // Looks up an existing window by its numeric `Window.id()`, returning a non-owning handle.
    + static fn from_id(id: u32) ?Window
    // Returns the active exclusive fullscreen `DisplayMode`, or `null` for borderless desktop fullscreen.
    + fn fullscreen_mode() ?DisplayMode
    // Returns `true` if the window currently has keyboard input focus.
    + fn has_input_focus() bool
    // Returns `true` if the window currently has mouse focus.
    + fn has_mouse_focus() bool
    // Hides the window.
    + fn hide() bool
    // Returns the numeric SDL3 window ID, or `0` if destroyed.
    + fn id() u32
    // Returns `true` if the window is currently in fullscreen mode.
    + fn is_fullscreen() bool
    // Returns `true` if the window is currently hidden.
    + fn is_hidden() bool
    // Returns `true` if the window is currently maximized.
    + fn is_maximized() bool
    // Returns `true` if the window is currently minimized.
    + fn is_minimized() bool
    // Returns `true` if the window is currently occluded.
    + fn is_occluded() bool
    // Returns `true` if this window handle is still valid.
    + get is_valid: bool
    // Returns `true` if the keyboard is grabbed by this window.
    + fn keyboard_grab() bool
    // Maximizes the window.
    + fn maximize() bool
    // Returns `(max_w, max_h)` configured for this window.
    + fn maximum_size() (i32, i32)
    // Minimizes (iconifies) the window.
    + fn minimize() bool
    // Returns `(min_w, min_h)` configured for this window.
    + fn minimum_size() (i32, i32)
    // Returns `true` if the mouse is grabbed by this window.
    + fn mouse_grab() bool
    // Returns the mouse confinement rectangle for this window, or `null` if unconstrained.
    + fn mouse_rect() ?Rect
    // Returns the current window opacity in `[0.0, 1.0]`, or `-1.0` on error.
    + fn opacity() f32
    // Returns a non-owning handle to this window's parent, or `null` if top-level.
    + fn parent() ?Window
    // Returns the ratio of physical pixels to logical window units.
    + fn pixel_density() f32
    // Returns `(x, y)` of the window's top-left corner in global desktop coordinates.
    + fn position() (i32, i32)
    // Returns the current taskbar/dock progress indicator state.
    + fn progress_state() ProgressState
    // Returns the current taskbar/dock progress value in `[0.0, 1.0]`, or `-1.0` on error.
    + fn progress_value() f32
    // Raises the window above other windows and requests input focus.
    + fn raise() bool
    // Returns the raw `SDL_Window*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Returns `true` if relative mouse mode is enabled for this window.
    + fn relative_mouse_mode() bool
    // Restores a minimized or maximized window to its normal size and position.
    + fn restore() bool
    // Returns the window's safe area rectangle (unobstructed by notches/system bars), or `null` on error.
    + fn safe_area() ?Rect
    // Sets whether the window stays above normal windows.
    + fn set_always_on_top(on_top: bool) bool
    // Constrains the window's client aspect ratio to `[min_aspect, max_aspect]` (`0.0` removes constraint).
    + fn set_aspect_ratio(min_aspect: f32, max_aspect: f32) bool
    // Enables or disables OS window decorations (title bar and frame).
    + fn set_bordered(bordered: bool) bool
    // Sets whether this window can receive input focus.
    + fn set_focusable(focusable: bool) bool
    // Enters or leaves fullscreen mode.
    + fn set_fullscreen(fullscreen: bool) bool
    // Sets the exclusive fullscreen `DisplayMode` (pass `null` for borderless fullscreen desktop).
    + fn set_fullscreen_mode(mode: ?DisplayMode) bool
    // Installs or removes a custom hit-test callback for borderless draggable/resizable windows.
    + fn set_hit_test(callback: ?fn(Point)(HitTestResult)) bool
    // Sets the window icon from an existing `Surface`.
    + fn set_icon(surface: Surface) bool
    // Sets the window icon from tightly packed 32-bit `[R, G, B, A]` pixels.
    + fn set_icon_rgba(width: i32, height: i32, rgba: local &[u8]) bool
    // Grabs or releases exclusive keyboard focus (including system shortcuts where supported).
    + fn set_keyboard_grab(grabbed: bool) bool
    // Sets the maximum client size in logical coordinates.
    + fn set_maximum_size(max_w: i32, max_h: i32) bool
    // Sets the minimum client size in logical coordinates.
    + fn set_minimum_size(min_w: i32, min_h: i32) bool
    // Sets whether this window is modal relative to its parent.
    + fn set_modal(modal: bool) bool
    // Confines or releases the mouse cursor within this window.
    + fn set_mouse_grab(grabbed: bool) bool
    // Confines the mouse cursor to a sub-rectangle within this window, or clears (`null`).
    + fn set_mouse_rect(rect: ?Rect) bool
    // Sets window opacity in `[0.0, 1.0]`.
    + fn set_opacity(opacity: f32) bool
    // Sets or clears (`null`) the parent window of this window.
    + fn set_parent(parent: ?Window) bool
    // Sets the window position in global desktop coordinates (or `WINDOWPOS_CENTERED` / `WINDOWPOS_UNDEFINED`).
    + fn set_position(x: i32, y: i32) bool
    // Sets the taskbar/dock progress indicator state for this window.
    + fn set_progress_state(state: ProgressState) bool
    // Sets the taskbar/dock progress value in `[0.0, 1.0]`.
    + fn set_progress_value(value: f32) bool
    // Enables or disables relative mouse mode (cursor hidden, infinite relative motion deltas).
    + fn set_relative_mouse_mode(enabled: bool) bool
    // Enables or disables user resizing of the window.
    + fn set_resizable(resizable: bool) bool
    // Sets the window client size in logical screen coordinates.
    + fn set_size(w: i32, h: i32) bool
    // Sets the logical text input rectangle and caret offset for OS IME candidate popups.
    + fn set_text_input_area(rect: Rect, cursor: i32 (0)) bool
    // Sets the window title bar text.
    + fn set_title(title: String) bool
    // Shows the window.
    + fn show() bool
    // Returns `(width, height)` in logical screen coordinates.
    + fn size() (i32, i32)
    // Returns `(width, height)` of the window's drawable surface in physical pixels.
    + fn size_in_pixels() (i32, i32)
    // Starts accepting UTF-8 text input (`EVENT_TEXT_INPUT` / `EVENT_TEXT_EDITING`) for this window.
    + fn start_text_input() bool
    // Stops accepting UTF-8 text input for this window.
    + fn stop_text_input() bool
    // Blocks until pending window state changes are applied by the windowing system.
    + fn sync() bool
    // Returns `true` if text input is currently active for this window.
    + fn text_input_active() bool
    // Returns the current window title bar text.
    + fn title() String
    // Warps the mouse cursor to `(x, y)` in logical coordinates within this window.
    + fn warp_mouse(x: f32, y: f32) void
}
```

```js
// Window state change event (`SDL_WindowEvent`).
+ struct WindowEvent {
    + data1: i32
    + data2: i32
    + timestamp: u64
    + type: u32
    + window_id: u32
}
```

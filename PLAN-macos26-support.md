# macOS 26 (Tahoe) Support Adaptation Plan

## Summary

Based on research, **macOS 26 (Tahoe)** was released on September 15, 2025, with the current stable version being **26.2**. The upstream Ice project has already released beta versions (0.11.13-dev.1 and 0.11.13-dev.2) for Tahoe support, but several issues remain.

### Key macOS 26 Changes Affecting Ice

1. **Liquid Glass Design** - New transparent menu bar design
2. **Menu Bar System Changes** - Third-party menu bar items can now be removed via System Settings
3. **"Allow in Menu Bar" Feature** - New System Settings option to disable app menu bar icons
4. **Expanded Control Center** - Controls can occupy multiple menu bar spots
5. **Final Intel Mac Support** - macOS 26 is the last version supporting Intel processors

### Known Issues from Upstream Betas

| Issue | Status | Impact |
|-------|--------|--------|
| "Unable to display menu bar items" error | Partially fixed | Critical - Core functionality |
| Menu Bar Layout blank (no icons visible) | Partially fixed | Critical - UI unusable |
| Ice Bar functionality broken | Known issue | High - Key feature |
| Item movement sluggish/failing | Known issue | Medium - UX degradation |
| Brightness difference with transparent menu bar | Known issue | Low - Visual glitch |
| Show on click/hover/scroll not working | Known issue | Medium - Feature broken |
| Auto-rehide not working | Known issue | Medium - Feature broken |

### Key Workarounds Discovered

1. **Enable "Displays have separate Spaces"** in Desktop & Dock settings restores full functionality
2. **Enable "Show menu bar background"** in System Settings fixes brightness issues
3. **Kill ControlCenter process** (`killall ControlCenter`) can fix item movement issues
4. **Restart Ice** can temporarily restore functionality

---

## Configuration Changes

### Raise Minimum Deployment Target

**Current:** macOS 14.0 (Sonoma)
**New:** macOS 15.0 (Sequoia)
**Build for:** macOS 16.0 (Tahoe)

**Files to modify:**
- `Ice.xcodeproj/project.pbxproj` (lines 236 and 294)

**Benefits of raising to macOS 15:**
- Remove macOS 14-specific workarounds
- Simplify codebase maintenance
- Focus compatibility testing on fewer OS versions
- Leverage macOS 15+ APIs that may help with Tahoe compatibility

---

## Implementation Phases

### Phase 1: Project Configuration (Priority: Critical)

**Files:**
- `Ice.xcodeproj/project.pbxproj`

**Tasks:**
1. [ ] Change `MACOSX_DEPLOYMENT_TARGET` from `14.0` to `15.0`
2. [ ] Add build configurations for macOS 16.0 (Tahoe)
3. [ ] Update any version-conditional compilation flags
4. [ ] Remove macOS 14-specific code paths

---

### Phase 2: Private CGS API Compatibility (Priority: Critical)

**Files:**
- `Ice/Bridging/Shims/Private.swift`
- `Ice/Bridging/Bridging.swift`

**Current Private APIs Used:**

```swift
// Connection APIs
CGSMainConnectionID() -> CGSConnectionID
CGSCopyConnectionProperty()
CGSSetConnectionProperty()

// Window APIs
CGSGetWindowList()
CGSGetOnScreenWindowList()
CGSGetProcessMenuBarWindowList()
CGSGetWindowCount()
CGSGetOnScreenWindowCount()
CGSGetScreenRectForWindow()

// Space APIs
CGSGetActiveSpace()
CGSCopySpacesForWindows()
CGSSpaceGetType()

// Event APIs
CGSEventIsAppUnresponsive()
```

**Tasks:**
1. [ ] Test all private CGS APIs on macOS 26 for availability
2. [ ] Add runtime detection for API availability
3. [ ] Create macOS 26-specific wrappers with `#available(macOS 16.0, *)`
4. [ ] Implement fallbacks using public APIs where possible:
   - Window enumeration → `CGWindowListCopyWindowInfo()`
   - Space detection → `NSWorkspace` notifications
5. [ ] Add error handling for API failures on macOS 26

---

### Phase 3: Deprecated API Migration (Priority: High)

**Files:**
- `Ice/Bridging/Shims/Deprecated.swift`
- `Ice/Bridging/Bridging.swift`
- `Ice/Utilities/ScreenCapture.swift`

**APIs to Replace:**

| Deprecated API | Replacement |
|----------------|-------------|
| `GetProcessForPID()` | `NSRunningApplication` APIs |
| `CGPreflightScreenCaptureAccess()` | ScreenCaptureKit APIs |
| `CGRequestScreenCaptureAccess()` | Already using `SCShareableContent` for macOS 15+ |

**Tasks:**
1. [ ] Replace `GetProcessForPID()` usage in `Bridging.responsivity(for:)` (line 261-262)
2. [ ] Update `ScreenCapture.checkPermissions()` to use ScreenCaptureKit on macOS 16+
3. [ ] Extend existing macOS 15+ workaround in `ScreenCapture.requestPermissions()` for macOS 16
4. [ ] Remove deprecated API calls entirely since minimum is now macOS 15

---

### Phase 4: Menu Bar Item Detection (Priority: Critical)

**Files:**
- `Ice/MenuBar/MenuBarItems/MenuBarItemManager.swift` (main logic)
- `Ice/MenuBar/MenuBarItems/MenuBarItem.swift`
- `Ice/MenuBar/MenuBarItems/MenuBarItemInfo.swift`

**Current Detection Flow:**
1. `Bridging.getWindowList(option: .menuBarItems)` gets menu bar windows
2. Uses private `CGSGetProcessMenuBarWindowList()` internally
3. Filters by window level and display bounds
4. Creates `MenuBarItem` objects from `WindowInfo`

**Known Issues on macOS 26:**
- Items return "Unable to display menu bar items" error
- Menu Bar Layout shows blank (no icons)
- Items disappear after moving

**Tasks:**
1. [ ] Investigate root cause of "Unable to display menu bar items" on macOS 26
2. [ ] Test if `CGWindowListCopyWindowInfo()` still works for menu bar detection
3. [ ] Add macOS 26 version checks for alternative detection methods
4. [ ] Handle new "Allow in Menu Bar" system setting
5. [ ] Test interaction with expanded Control Center
6. [ ] Add detection for Liquid Glass transparency state

---

### Phase 5: Window Management & Ice Bar (Priority: High)

**Files:**
- `Ice/MenuBar/Appearance/MenuBarOverlayPanel.swift`
- `Ice/UI/IceBar/IceBar.swift`
- `Ice/UI/IceBar/IceBarColorManager.swift`
- `Ice/UI/IceBar/IceBarLocation.swift`

**Known Issues:**
- Ice Bar functionality not working on macOS 26
- Brightness difference behind transparent menu bar
- Item movement sluggish

**Tasks:**
1. [ ] Test `NSPanel` with `.nonactivatingPanel` on macOS 26
2. [ ] Verify window level assignments work correctly
3. [ ] Update overlay transparency for Liquid Glass design
4. [ ] Fix Ice Bar positioning with new menu bar architecture
5. [ ] Handle show on click/hover/scroll features
6. [ ] Implement auto-rehide functionality for macOS 26

---

### Phase 6: Liquid Glass Design Adoption (Priority: Medium)

**Files:**
- `Ice/UI/Views/VisualEffectView.swift`
- `Ice/UI/IceBar/IceBarColorManager.swift`
- `Ice/MenuBar/Appearance/MenuBarAppearanceManager.swift`

**Tasks:**
1. [ ] Adopt Liquid Glass visual style for Ice UI elements
2. [ ] Update blur effects to match system style
3. [ ] Handle transparent vs opaque menu bar states
4. [ ] Test appearance customization features with Liquid Glass
5. [ ] Add detection for "Show menu bar background" system setting

---

### Phase 7: Screen Capture Updates (Priority: Medium)

**Files:**
- `Ice/Utilities/ScreenCapture.swift`
- `Ice/Permissions/Permission.swift`

**Tasks:**
1. [ ] Test `CGImage.windowListImage()` on macOS 26
2. [ ] Migrate to ScreenCaptureKit fully if CGWindowList APIs deprecated
3. [ ] Update permission checks for any new macOS 26 requirements
4. [ ] Handle capture of items behind Liquid Glass

---

### Phase 8: Space Management (Priority: Medium)

**Files:**
- `Ice/Bridging/Bridging.swift` (Space-related functions)
- `Ice/MenuBar/MenuBarManager.swift`

**Current Implementation:**
- `CGSGetActiveSpace()` for active space ID
- `CGSCopySpacesForWindows()` for window-to-space mapping
- `CGSSpaceGetType()` for fullscreen detection

**Tasks:**
1. [ ] Test private space APIs on macOS 26
2. [ ] Investigate "Displays have separate Spaces" workaround reason
3. [ ] Implement alternative space detection using public APIs if needed
4. [ ] Handle fullscreen app interactions

---

### Phase 9: SwiftUI Updates (Priority: Low)

**Files:**
- `Ice/UI/Views/SectionedList.swift`
- Various SwiftUI view files

**Current macOS 15 handling in SectionedList.swift:**
```swift
if #available(macOS 15.0, *) {
    // Different scroll indicator margin behavior
}
```

**Tasks:**
1. [ ] Extend version checks for macOS 16 if needed
2. [ ] Test all SwiftUI components on macOS 26
3. [ ] Update deprecated SwiftUI modifiers
4. [ ] Adopt any new Liquid Glass SwiftUI materials

---

### Phase 10: Method Swizzling Review (Priority: Low)

**Files:**
- `Ice/Swizzling/NSSplitViewItem+swizzledCanCollapse.swift`

**Tasks:**
1. [ ] Test if NSSplitViewItem swizzling works on macOS 26
2. [ ] Add version check before attempting swizzle
3. [ ] Implement graceful degradation if swizzling fails
4. [ ] Consider alternative approaches to prevent collapse

---

### Phase 11: External Dependencies (Priority: Medium)

**Dependencies:**
- AXSwift (Accessibility)
- Sparkle (Auto-updates)
- LaunchAtLogin
- CompactSlider
- IfritStatic

**Tasks:**
1. [ ] Check AXSwift for macOS 26 compatibility
2. [ ] Update Sparkle framework if needed
3. [ ] Verify LaunchAtLogin works on macOS 26
4. [ ] Test all Swift Package dependencies

---

### Phase 12: Testing & Validation (Priority: Critical)

**Test Cases:**

**Core Functionality:**
- [ ] Menu bar items are detected correctly
- [ ] Hide/show items works
- [ ] Item arrangement via drag-and-drop works
- [ ] Control items (Ice icon, hidden section icon) function correctly

**Ice Bar:**
- [ ] Ice Bar displays when triggered
- [ ] Hidden items appear in Ice Bar
- [ ] Clicking items in Ice Bar works
- [ ] Auto-hide functionality works

**Appearance:**
- [ ] Menu bar appearance customization works
- [ ] Tint, shadow, border effects work
- [ ] Works with both transparent and opaque menu bar

**Edge Cases:**
- [ ] Multiple displays
- [ ] Fullscreen apps
- [ ] Mission Control transitions
- [ ] "Displays have separate Spaces" on/off
- [ ] "Show menu bar background" on/off

---

## Priority Order

1. **Must Complete** (Core functionality):
   - Phase 1: Project Configuration
   - Phase 2: Private CGS API Compatibility
   - Phase 4: Menu Bar Item Detection
   - Phase 12: Testing & Validation

2. **High Priority** (Key features):
   - Phase 3: Deprecated API Migration
   - Phase 5: Window Management & Ice Bar

3. **Medium Priority** (Enhanced features):
   - Phase 6: Liquid Glass Design Adoption
   - Phase 7: Screen Capture Updates
   - Phase 8: Space Management
   - Phase 11: External Dependencies

4. **Low Priority** (Polish):
   - Phase 9: SwiftUI Updates
   - Phase 10: Method Swizzling Review

---

## Key Files Summary

| File | Priority | Risk | Lines |
|------|----------|------|-------|
| `Ice.xcodeproj/project.pbxproj` | Critical | Low | - |
| `Ice/Bridging/Shims/Private.swift` | Critical | High | 130 |
| `Ice/Bridging/Bridging.swift` | Critical | High | 278 |
| `Ice/MenuBar/MenuBarItems/MenuBarItemManager.swift` | Critical | High | ~1700 |
| `Ice/MenuBar/MenuBarItems/MenuBarItem.swift` | Critical | Medium | 241 |
| `Ice/Bridging/Shims/Deprecated.swift` | High | High | 14 |
| `Ice/Utilities/ScreenCapture.swift` | High | Medium | 100 |
| `Ice/MenuBar/Appearance/MenuBarOverlayPanel.swift` | High | Medium | ~800 |
| `Ice/UI/IceBar/IceBar.swift` | High | Medium | ~400 |

---

## References

- [macOS Tahoe 26 Release Notes](https://developer.apple.com/documentation/macos-release-notes/macos-26-release-notes)
- [macOS Tahoe 26.2 Release Notes](https://developer.apple.com/documentation/macos-release-notes/macos-26_2-release-notes)
- [Ice GitHub Issues - macOS 26](https://github.com/jordanbaird/Ice/issues?q=tahoe)
- [Ice 0.11.13-dev.2 Release](https://github.com/jordanbaird/Ice/releases/tag/0.11.13-dev.2)
- [Ice Tahoe Discussion](https://github.com/jordanbaird/Ice/discussions/672)

---

## Notes

- The upstream Ice project has already begun macOS 26 adaptation with beta releases
- Key workaround: "Displays have separate Spaces" setting fixes many issues
- Apple's Liquid Glass design requires visual updates throughout the app
- Private CGS APIs remain the biggest risk factor
- The transparent menu bar introduces brightness/contrast challenges

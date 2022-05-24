Type: ProjectM.UI.OptionsPanel_Graphics:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.OptionsPanel_Graphics/LocalizedQualitySetting
		ProjectM.UI.OptionsPanel_Graphics/LocalizedWindowMode
		ProjectM.UI.OptionsPanel_Graphics/LocalizedGraphicsPreset
		ProjectM.UI.OptionsPanel_Graphics/LocalizedClothSpeed
		ProjectM.UI.OptionsPanel_Graphics/LocalizedFSRQualityMode
		ProjectM.UI.OptionsPanel_Graphics/<>c
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass60_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass61_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass62_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass64_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass67_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass68_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass69_0
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass69_1

	Static Field: _MIN_BRIGHTNESS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.5

	Static Field: _MAX_BRIGHTNESS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: ContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CheckboxPrefab
		Type: ProjectM.UI.Options_Control_Checkbox
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SliderPrefab
		Type: ProjectM.UI.Options_Control_Slider
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DropdownPrefab
		Type: ProjectM.UI.Options_Control_Dropdown
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CategoryHeaderPrefab
		Type: ProjectM.UI.OptionsCategoryHeader
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LK_Advanced
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LK_General
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: LK_GraphicsPreset
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LK_Brightness
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LK_Display
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: LK_Resolution
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LK_WindowMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LK_Quality
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LK_AmbientOcclusionQuality
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LK_BloomQuality
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LK_ShadowQuality
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LK_VolumetricFogQuality
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LK_VerticalSync
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LK_MotionBlur
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LK_DepthOfField
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: LK_HighQualityVegetation
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x140
		Has Default: False

	Field: LK_LowQualityAtmosphere
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: LK_DynamicResolution
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x160
		Has Default: False

	Field: LK_ScreenShake
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x170
		Has Default: False

	Field: LK_AntiAliasingMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LK_FSRQualityMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x190
		Has Default: False

	Field: LK_ClothQualityMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LK_ClothUpdateRate
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: LK_Value
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: LK_ValuePercent
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: LK_BloodEffectsEnabled
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _ClientSettings
		Type: ProjectM.ClientSettings
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _Settings
		Type: ProjectM.GraphicsSettings
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: LocalizedQualities
		Type: System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedQualitySetting>
		Offset in Defining Type: 0x200
		Has Default: False

	Field: LocalizedWindowModes
		Type: System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedWindowMode>
		Offset in Defining Type: 0x208
		Has Default: False

	Field: LocalizedGraphicsPresets
		Type: System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedGraphicsPreset>
		Offset in Defining Type: 0x210
		Has Default: False

	Field: LocalizedClothSpeeds
		Type: System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedClothSpeed>
		Offset in Defining Type: 0x218
		Has Default: False

	Field: LocalizedFSRQualityModes
		Type: System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedFSRQualityMode>
		Offset in Defining Type: 0x220
		Has Default: False

	Field: RedrawableEntries
		Type: System.Collections.Generic.List`1<UnityEngine.MonoBehaviour>
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _FSR
		Type: ProjectM.UI.Options_Control_Dropdown
		Offset in Defining Type: 0x230
		Has Default: False

	Field: NeedsRefresh
		Type: System.Boolean
		Offset in Defining Type: 0x238
		Has Default: False

	Field: NeedsHybridModelRefresh
		Type: System.Boolean
		Offset in Defining Type: 0x239
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6D90
		Ram Offset 0x1835e7f90
		Virtual Method Slot: 65535

	Method: InvertBrightness:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x035E68D0
		Ram Offset 0x1835e7ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: brightness
			Type: System.Single
			Default Value: 
	Method: RemapBrightnessTo01:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x035E6D10
		Ram Offset 0x1835e7f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: brightness
			Type: System.Single
			Default Value: 
	Method: Mul100:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02ABDDF0
		Ram Offset 0x182abeff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6AB0
		Ram Offset 0x1835e7cb0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E8110
		Ram Offset 0x1835e9310
		Virtual Method Slot: 65535

	Method: SetVerticalSync:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E5150
		Ram Offset 0x1835e6350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddToggle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E5F20
		Ram Offset 0x1835e7120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: initValueFunc
			Type: System.Func`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E5DC0
		Ram Offset 0x1835e6fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: valueKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: initValueFunc
			Type: System.Func`1<System.Single>
			Default Value: 
		Parameter 5:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
		Parameter 6:
			Name: displayValueTransformer
			Type: System.Func`2<System.Single, System.Single>
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E5CA0
		Ram Offset 0x1835e6ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: valueKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
		Parameter 6:
			Name: displayValueTransformer
			Type: System.Func`2<System.Single, System.Single>
			Default Value: 
	Method: AddQualityDropdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E5220
		Ram Offset 0x1835e6420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting>
			Default Value: 
		Parameter 2:
			Name: getQualitySetting
			Type: System.Func`1<ProjectM.QualitySetting>
			Default Value: 
	Method: AddAntiAliasingDropdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E3DE0
		Ram Offset 0x1835e4fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: getQualitySetting
			Type: System.Func`1<ProjectM.AntiAliasingMode>
			Default Value: 
	Method: AddFSRQualityDropdown:
		Accessibility: Private
		Return Type: ProjectM.UI.Options_Control_Dropdown
		File Offset 0x035E46C0
		Ram Offset 0x1835e58c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: InitializeFSR:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6870
		Ram Offset 0x1835e7a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.Options_Control_Dropdown
			Default Value: 
	Method: AddGraphicsPresetDropdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E4C30
		Ram Offset 0x1835e5e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<ProjectM.PresetMode>
			Default Value: 
		Parameter 2:
			Name: getPresetSetting
			Type: System.Func`1<ProjectM.PresetMode>
			Default Value: 
	Method: ChangeGraphicsPreset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6040
		Ram Offset 0x1835e7240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newMode
			Type: ProjectM.PresetMode
			Default Value: 
	Method: CheckForGraphicsPresetChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6190
		Ram Offset 0x1835e7390
		Virtual Method Slot: 65535

	Method: AddClothUpdateDropdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E41A0
		Ram Offset 0x1835e53a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<ProjectM.ClothUpdateSpeed>
			Default Value: 
		Parameter 2:
			Name: getQualitySetting
			Type: System.Func`1<ProjectM.ClothUpdateSpeed>
			Default Value: 
	Method: FullScreenModeDropdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6370
		Ram Offset 0x1835e7570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<UnityEngine.FullScreenMode>
			Default Value: 
		Parameter 2:
			Name: getQualitySetting
			Type: System.Func`1<UnityEngine.FullScreenMode>
			Default Value: 
	Method: AddResolutionsDropdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E5720
		Ram Offset 0x1835e6920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<Unity.Mathematics.int2>
			Default Value: 
		Parameter 2:
			Name: getQualitySetting
			Type: System.Func`1<Unity.Mathematics.int2>
			Default Value: 
	Method: RedrawEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6B60
		Ram Offset 0x1835e7d60
		Virtual Method Slot: 65535

	Method: OnAntiAliasingModeChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E6900
		Ram Offset 0x1835e7b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.AntiAliasingMode
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E8140
		Ram Offset 0x1835e9340
		Virtual Method Slot: 65535

	Method: <Start>b__49_0:
		Accessibility: Private
		Return Type: ProjectM.PresetMode
		File Offset 0x035E7B90
		Ram Offset 0x1835e8d90
		Virtual Method Slot: 65535

	Method: <Start>b__49_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7D10
		Ram Offset 0x1835e8f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: <Start>b__49_2:
		Accessibility: Private
		Return Type: Unity.Mathematics.int2
		File Offset 0x035E7EC0
		Ram Offset 0x1835e90c0
		Virtual Method Slot: 65535

	Method: <Start>b__49_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7F90
		Ram Offset 0x1835e9190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: UnityEngine.FullScreenMode
			Default Value: 
	Method: <Start>b__49_5:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x035E7FE0
		Ram Offset 0x1835e91e0
		Virtual Method Slot: 65535

	Method: <Start>b__49_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E8030
		Ram Offset 0x1835e9230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: <Start>b__49_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E8090
		Ram Offset 0x1835e9290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: <Start>b__49_8:
		Accessibility: Private
		Return Type: ProjectM.QualitySetting
		File Offset 0x035E80C0
		Ram Offset 0x1835e92c0
		Virtual Method Slot: 65535

	Method: <Start>b__49_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E80E0
		Ram Offset 0x1835e92e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: <Start>b__49_10:
		Accessibility: Private
		Return Type: ProjectM.QualitySetting
		File Offset 0x035E7BB0
		Ram Offset 0x1835e8db0
		Virtual Method Slot: 65535

	Method: <Start>b__49_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7BD0
		Ram Offset 0x1835e8dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: <Start>b__49_12:
		Accessibility: Private
		Return Type: ProjectM.QualitySetting
		File Offset 0x035E7C00
		Ram Offset 0x1835e8e00
		Virtual Method Slot: 65535

	Method: <Start>b__49_13:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7C20
		Ram Offset 0x1835e8e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: <Start>b__49_14:
		Accessibility: Private
		Return Type: ProjectM.QualitySetting
		File Offset 0x035E7C50
		Ram Offset 0x1835e8e50
		Virtual Method Slot: 65535

	Method: <Start>b__49_15:
		Accessibility: Private
		Return Type: ProjectM.AntiAliasingMode
		File Offset 0x035E7C70
		Ram Offset 0x1835e8e70
		Virtual Method Slot: 65535

	Method: <Start>b__49_16:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x035E7C90
		Ram Offset 0x1835e8e90
		Virtual Method Slot: 65535

	Method: <Start>b__49_17:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7CB0
		Ram Offset 0x1835e8eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__49_18:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x035E7CD0
		Ram Offset 0x1835e8ed0
		Virtual Method Slot: 65535

	Method: <Start>b__49_19:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7CF0
		Ram Offset 0x1835e8ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__49_20:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x035E7D60
		Ram Offset 0x1835e8f60
		Virtual Method Slot: 65535

	Method: <Start>b__49_21:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7D80
		Ram Offset 0x1835e8f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__49_22:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x035E7DA0
		Ram Offset 0x1835e8fa0
		Virtual Method Slot: 65535

	Method: <Start>b__49_23:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7DC0
		Ram Offset 0x1835e8fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__49_24:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x035E7DF0
		Ram Offset 0x1835e8ff0
		Virtual Method Slot: 65535

	Method: <Start>b__49_25:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7E10
		Ram Offset 0x1835e9010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__49_26:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x035E7E40
		Ram Offset 0x1835e9040
		Virtual Method Slot: 65535

	Method: <Start>b__49_27:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7E60
		Ram Offset 0x1835e9060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__49_28:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x035E7E80
		Ram Offset 0x1835e9080
		Virtual Method Slot: 65535

	Method: <Start>b__49_29:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7EA0
		Ram Offset 0x1835e90a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: <Start>b__49_30:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7EE0
		Ram Offset 0x1835e90e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: <Start>b__49_31:
		Accessibility: Private
		Return Type: ProjectM.QualitySetting
		File Offset 0x035E7F20
		Ram Offset 0x1835e9120
		Virtual Method Slot: 65535

	Method: <Start>b__49_32:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035E7F40
		Ram Offset 0x1835e9140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: ProjectM.ClothUpdateSpeed
			Default Value: 
	Method: <Start>b__49_33:
		Accessibility: Private
		Return Type: ProjectM.ClothUpdateSpeed
		File Offset 0x035E7F70
		Ram Offset 0x1835e9170
		Virtual Method Slot: 65535

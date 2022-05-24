Type: ProjectM.UI.OptionsPanel_Sound:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.OptionsPanel_Sound/<>c
		ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass57_0
		ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass58_0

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

	Field: LK_AudioSettings
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LK_DisableAllSounds
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: LK_DisableMusic
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LK_MonoSound
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LK_SoundInBackground
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: LK_Volume
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LK_Master
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LK_Effects
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LK_Music
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LK_Ambience
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LK_VoiceLines
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LK_UIEffects
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LK_Misc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LK_Soundcard
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LK_VoiceSoundcard
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: LK_VoiceMicSoundcard
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x140
		Has Default: False

	Field: LK_VOIPEffects
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: LK_PushToTalk
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x160
		Has Default: False

	Field: LK_Autojoin
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x170
		Has Default: False

	Field: LK_Connected
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LK_VoiceChat
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x190
		Has Default: False

	Field: LK_VolumeValue
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LK_DefaultSoundCard
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: _StudioManager
		Type: Stunlock.Fmod.StudioManager
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: _StudioSystem
		Type: FMOD.Studio.System
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: _CoreSystem
		Type: FMOD.System
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: _ClientSettings
		Type: ProjectM.ClientSettings
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _Settings
		Type: ProjectM.SoundSettings
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: _Drivers
		Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _DriversTmp
		Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>>
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: _VoipInputDrivers
		Type: System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>>
		Offset in Defining Type: 0x200
		Has Default: False

	Field: _VoipOutputDrivers
		Type: System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>>
		Offset in Defining Type: 0x208
		Has Default: False

	Field: _DriverDropdownOptions
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x210
		Has Default: False

	Field: _VoipInputDriverDropdownOptions
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x218
		Has Default: False

	Field: _VoipOutputDriverDropdownOptions
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x220
		Has Default: False

	Field: _DriverDropdown
		Type: ProjectM.UI.Options_Control_Dropdown
		Offset in Defining Type: 0x228
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C8C0
		Ram Offset 0x184b5d4c0
		Virtual Method Slot: 65535

	Method: SetMono:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: UpdateDriverList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E160
		Ram Offset 0x184b5ed60
		Virtual Method Slot: 65535

	Method: HasDriversChanged:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5C0B0
		Ram Offset 0x184b5ccb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newDrivers
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid, System.String>>
			Default Value: 
		Parameter 1:
			Name: prevDrivers
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid, System.String>>
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C620
		Ram Offset 0x184b5d220
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E580
		Ram Offset 0x184b5f180
		Virtual Method Slot: 65535

	Method: AddSoundDriverDropDown:
		Accessibility: Private
		Return Type: ProjectM.UI.Options_Control_Dropdown
		File Offset 0x04B5B3F0
		Ram Offset 0x184b5bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: GetDropdownOptions:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x04B5B9C0
		Ram Offset 0x184b5c5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tuples
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid, System.String>>
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: GetVoipDropdownOptions:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x04B5BEF0
		Ram Offset 0x184b5caf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tuples
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.String, System.String>>
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: AddDropDown:
		Accessibility: Private
		Return Type: ProjectM.UI.Options_Control_Dropdown
		File Offset 0x04B5B0F0
		Ram Offset 0x184b5bcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
		Parameter 2:
			Name: selectedIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Int32>
			Default Value: 
	Method: GetIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04B5BB80
		Ram Offset 0x184b5c780
		Virtual Method Slot: 65535

	Method: TryGetAvailableDrivers:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B5D7B0
		Ram Offset 0x184b5e3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: drivers
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid, System.String>>
			Default Value: 
	Method: GetCurrentDriver:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B5B850
		Ram Offset 0x184b5c450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: guid
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: name
			Type: System.String
			Default Value: 
	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5B1A0
		Ram Offset 0x184b5bda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddToggle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5A240
		Ram Offset 0x184b5ae40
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
	Method: AddBusVolumeSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AE90
		Ram Offset 0x184b5ba90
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
			Name: busGuid
			Type: System.Guid
			Default Value: 
		Parameter 3:
			Name: applySetting
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
	Method: AddVcaVolumeSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5B520
		Ram Offset 0x184b5c120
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
			Name: vcaGuid
			Type: System.Guid
			Default Value: 
		Parameter 3:
			Name: applySetting
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5B2C0
		Ram Offset 0x184b5bec0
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
		File Offset 0x04B5B1D0
		Ram Offset 0x184b5bdd0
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
	Method: VolumeDisplayValueTransform:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01A29C70
		Ram Offset 0x181a2a870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: GetBusVolume:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x04B5B7E0
		Ram Offset 0x184b5c3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busGuid
			Type: System.Guid
			Default Value: 
	Method: SetBusVolume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C7E0
		Ram Offset 0x184b5d3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busGuid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: GetBusMute:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5B780
		Ram Offset 0x184b5c380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busGuid
			Type: System.Guid
			Default Value: 
	Method: SetBusMute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C6B0
		Ram Offset 0x184b5d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busGuid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: GetVcaVolume:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x04B5BE80
		Ram Offset 0x184b5ca80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vcaGuid
			Type: System.Guid
			Default Value: 
	Method: SetVcaVolume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C840
		Ram Offset 0x184b5d440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vcaGuid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: SetVoiceVolume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C8A0
		Ram Offset 0x184b5d4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: LogAllBanksAndBuses:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5C350
		Ram Offset 0x184b5cf50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B5E5D0
		Ram Offset 0x184b5f1d0
		Virtual Method Slot: 65535

	Method: <Start>b__42_0:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5DB50
		Ram Offset 0x184b5e750
		Virtual Method Slot: 65535

	Method: <Start>b__42_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DD00
		Ram Offset 0x184b5e900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5DF40
		Ram Offset 0x184b5eb40
		Virtual Method Slot: 65535

	Method: <Start>b__42_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E000
		Ram Offset 0x184b5ec00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_4:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5E0A0
		Ram Offset 0x184b5eca0
		Virtual Method Slot: 65535

	Method: <Start>b__42_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E0C0
		Ram Offset 0x184b5ecc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_6:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5E0E0
		Ram Offset 0x184b5ece0
		Virtual Method Slot: 65535

	Method: <Start>b__42_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E100
		Ram Offset 0x184b5ed00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E120
		Ram Offset 0x184b5ed20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5E140
		Ram Offset 0x184b5ed40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DC00
		Ram Offset 0x184b5e800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DC20
		Ram Offset 0x184b5e820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_12:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DC40
		Ram Offset 0x184b5e840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_13:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DC60
		Ram Offset 0x184b5e860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_14:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5DC80
		Ram Offset 0x184b5e880
		Virtual Method Slot: 65535

	Method: <Start>b__42_15:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DCA0
		Ram Offset 0x184b5e8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_18:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5DCC0
		Ram Offset 0x184b5e8c0
		Virtual Method Slot: 65535

	Method: <Start>b__42_19:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DCE0
		Ram Offset 0x184b5e8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_20:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DDA0
		Ram Offset 0x184b5e9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newIndex
			Type: System.Int32
			Default Value: 
	Method: <Start>b__42_21:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5DE70
		Ram Offset 0x184b5ea70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newIndex
			Type: System.Int32
			Default Value: 
	Method: <AddSoundDriverDropDown>b__48_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5D9B0
		Ram Offset 0x184b5e5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newIndex
			Type: System.Int32
			Default Value: 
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
		File Offset 0x02ABC0E0
		Ram Offset 0x182abd2e0
		Virtual Method Slot: 65535

	Method: SetMono:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: UpdateDriverList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD980
		Ram Offset 0x182abeb80
		Virtual Method Slot: 65535

	Method: HasDriversChanged:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABB8D0
		Ram Offset 0x182abcad0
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
		File Offset 0x02ABBE40
		Ram Offset 0x182abd040
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABDDA0
		Ram Offset 0x182abefa0
		Virtual Method Slot: 65535

	Method: AddSoundDriverDropDown:
		Accessibility: Private
		Return Type: ProjectM.UI.Options_Control_Dropdown
		File Offset 0x02ABAC10
		Ram Offset 0x182abbe10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: GetDropdownOptions:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x02ABB1E0
		Ram Offset 0x182abc3e0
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
		File Offset 0x02ABB710
		Ram Offset 0x182abc910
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
		File Offset 0x02ABA910
		Ram Offset 0x182abbb10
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
		File Offset 0x02ABB3A0
		Ram Offset 0x182abc5a0
		Virtual Method Slot: 65535

	Method: TryGetAvailableDrivers:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02ABCFD0
		Ram Offset 0x182abe1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: drivers
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid, System.String>>
			Default Value: 
	Method: GetCurrentDriver:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02ABB070
		Ram Offset 0x182abc270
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
		File Offset 0x02ABA9C0
		Ram Offset 0x182abbbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddToggle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AB9A60
		Ram Offset 0x182abac60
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
		File Offset 0x02ABA6B0
		Ram Offset 0x182abb8b0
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
		File Offset 0x02ABAD40
		Ram Offset 0x182abbf40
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
		File Offset 0x02ABAAE0
		Ram Offset 0x182abbce0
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
		File Offset 0x02ABA9F0
		Ram Offset 0x182abbbf0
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
		File Offset 0x02ABDDF0
		Ram Offset 0x182abeff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: GetBusVolume:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02ABB000
		Ram Offset 0x182abc200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busGuid
			Type: System.Guid
			Default Value: 
	Method: SetBusVolume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABC000
		Ram Offset 0x182abd200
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
		File Offset 0x02ABAFA0
		Ram Offset 0x182abc1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busGuid
			Type: System.Guid
			Default Value: 
	Method: SetBusMute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABBED0
		Ram Offset 0x182abd0d0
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
		File Offset 0x02ABB6A0
		Ram Offset 0x182abc8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vcaGuid
			Type: System.Guid
			Default Value: 
	Method: SetVcaVolume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABC060
		Ram Offset 0x182abd260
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
		File Offset 0x02ABC0C0
		Ram Offset 0x182abd2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: LogAllBanksAndBuses:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABBB70
		Ram Offset 0x182abcd70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ABDE10
		Ram Offset 0x182abf010
		Virtual Method Slot: 65535

	Method: <Start>b__42_0:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABD370
		Ram Offset 0x182abe570
		Virtual Method Slot: 65535

	Method: <Start>b__42_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD520
		Ram Offset 0x182abe720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABD760
		Ram Offset 0x182abe960
		Virtual Method Slot: 65535

	Method: <Start>b__42_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD820
		Ram Offset 0x182abea20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_4:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABD8C0
		Ram Offset 0x182abeac0
		Virtual Method Slot: 65535

	Method: <Start>b__42_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD8E0
		Ram Offset 0x182abeae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_6:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABD900
		Ram Offset 0x182abeb00
		Virtual Method Slot: 65535

	Method: <Start>b__42_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD920
		Ram Offset 0x182abeb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD940
		Ram Offset 0x182abeb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD960
		Ram Offset 0x182abeb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD420
		Ram Offset 0x182abe620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD440
		Ram Offset 0x182abe640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_12:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD460
		Ram Offset 0x182abe660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_13:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD480
		Ram Offset 0x182abe680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Start>b__42_14:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABD4A0
		Ram Offset 0x182abe6a0
		Virtual Method Slot: 65535

	Method: <Start>b__42_15:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD4C0
		Ram Offset 0x182abe6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_18:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABD4E0
		Ram Offset 0x182abe6e0
		Virtual Method Slot: 65535

	Method: <Start>b__42_19:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD500
		Ram Offset 0x182abe700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__42_20:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD5C0
		Ram Offset 0x182abe7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newIndex
			Type: System.Int32
			Default Value: 
	Method: <Start>b__42_21:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD690
		Ram Offset 0x182abe890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newIndex
			Type: System.Int32
			Default Value: 
	Method: <AddSoundDriverDropDown>b__48_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABD1D0
		Ram Offset 0x182abe3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newIndex
			Type: System.Int32
			Default Value: 
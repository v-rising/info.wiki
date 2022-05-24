Type: ProjectM.UI.Options_ControlsPanel:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.Options_ControlsPanel/State

	Field: CategoryHeaderPrefab
		Type: ProjectM.UI.OptionsCategoryHeader
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ControlsInputEntryPrefab
		Type: ProjectM.UI.ControlsInputEntry
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: PopupPrefab
		Type: UnityEngine.MonoBehaviour
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PopupRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: AssignSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ClearSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x60
		Has Default: False

	Field: CancelSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ResetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LK_Category_Movement
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: LK_Category_SkillsAndAttacks
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LK_Category_General
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: LK_Category_Camera
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LK_Category_Panels
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: LK_Category_ActionBar
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LK_Category_Building
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: CurrentState
		Type: ProjectM.UI.Options_ControlsPanel/State
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _Values
		Type: System.Int32[]
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _Keys
		Type: System.Boolean[]
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _Popup
		Type: UnityEngine.MonoBehaviour
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _SavedEntry
		Type: ProjectM.UI.ControlsInputEntry
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _SavedPrimary
		Type: System.Boolean
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _SavedPositive
		Type: System.Boolean
		Offset in Defining Type: 0x129
		Has Default: False

	Field: _Entries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ControlsInputEntry>
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _SavedInputFlag
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _SavedAnalog
		Type: ProjectM.AnalogInput
		Offset in Defining Type: 0x140
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F210
		Ram Offset 0x184b5fe10
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F800
		Ram Offset 0x184b60400
		Virtual Method Slot: 65535

	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F1A0
		Ram Offset 0x184b5fda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F090
		Ram Offset 0x184b5fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: AddEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5EF70
		Ram Offset 0x184b5fb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 1:
			Name: positive
			Type: System.Boolean
			Default Value: 
	Method: OnEntryButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F520
		Ram Offset 0x184b60120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ControlsInputEntry
			Default Value: 
		Parameter 1:
			Name: primary
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 3:
			Name: analogInput
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 4:
			Name: positive
			Type: System.Boolean
			Default Value: 
	Method: SetState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F6F0
		Ram Offset 0x184b602f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: ProjectM.UI.Options_ControlsPanel/State
			Default Value: 
	Method: InitPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F450
		Ram Offset 0x184b60050
		Virtual Method Slot: 65535

	Method: ClosePopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F420
		Ram Offset 0x184b60020
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5FFC0
		Ram Offset 0x184b60bc0
		Virtual Method Slot: 65535

	Method: UpdateEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5FE10
		Ram Offset 0x184b60a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pressedKeyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: OnResetButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F5A0
		Ram Offset 0x184b601a0
		Virtual Method Slot: 65535

	Method: RefreshAll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5F5D0
		Ram Offset 0x184b601d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B60330
		Ram Offset 0x184b60f30
		Virtual Method Slot: 65535

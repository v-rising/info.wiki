Type: ProjectM.UI.ConnectionFeedbackSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: ICON_MIN_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ICON_MAX_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2.5

	Static Field: POPUP_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: POPUP_FRAMES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Field: _ClientNetworkStateAccessor
		Type: SingletonAccessor`1<ProjectM.Network.ClientNetworkState>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ClientReplayPlayerEnabledAccessor
		Type: SingletonAccessor`1<ProjectM.Replays.ClientReplayPlayerEnabled>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ClientBootstrapSystem
		Type: ProjectM.ClientBootstrapSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Icon
		Type: ProjectM.UI.SlowConnectionIcon
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Popup
		Type: ProjectM.UI.SimplePopup
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LostConnectionString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011027C0
		Ram Offset 0x1811033c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011028D0
		Ram Offset 0x1811034d0
		Virtual Method Slot: 13

	Method: OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824AA0
		Ram Offset 0x1808256a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4

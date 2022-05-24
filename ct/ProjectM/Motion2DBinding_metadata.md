Type: StunShared.UI.Motion2DBinding:
	Base Class: 
		StunShared.UI.Motion2DNGUIBinding

	Interfaces:

	Field: PlaybackType
		Type: StunShared.UI.PlaybackType
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: PlayOnEnable
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _EnableTime
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _PreviousT
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_EvaluateDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02624110
		Ram Offset 0x182625310
		Virtual Method Slot: 6

	Method: set_EvaluateDuration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02624150
		Ram Offset 0x182625350
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_EnableTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DE60
		Ram Offset 0x182b0f060
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035C9490
		Ram Offset 0x1835ca690
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035C94E0
		Ram Offset 0x1835ca6e0
		Virtual Method Slot: 65535

	Method: EvaluateTime:
		Accessibility: Public
		Return Type: StunShared.UI.Evaluateable/State
		File Offset 0x035C93C0
		Ram Offset 0x1835ca5c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: elapsed
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: invokeEventCallbacks
			Type: System.Boolean
			Default Value: True
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C9540
		Ram Offset 0x1835ca740
		Virtual Method Slot: 65535

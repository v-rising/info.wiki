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
		File Offset 0x00DE9FB0
		Ram Offset 0x180deabb0
		Virtual Method Slot: 6

	Method: set_EvaluateDuration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE9FF0
		Ram Offset 0x180deabf0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_EnableTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCD80
		Ram Offset 0x1811dd980
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEB7C0
		Ram Offset 0x184cec3c0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEB810
		Ram Offset 0x184cec410
		Virtual Method Slot: 65535

	Method: EvaluateTime:
		Accessibility: Public
		Return Type: StunShared.UI.Evaluateable/State
		File Offset 0x04CEB6F0
		Ram Offset 0x184cec2f0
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
		File Offset 0x04CEB870
		Ram Offset 0x184cec470
		Virtual Method Slot: 65535

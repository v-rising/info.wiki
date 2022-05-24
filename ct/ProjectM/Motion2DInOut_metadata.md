Type: StunShared.UI.Motion2DInOut:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		StunShared.UI.Motion2DInOut/Direction

	Field: InMotions
		Type: System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OutDelay
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OutMotions
		Type: System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InTime
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _OutTime
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _Direction
		Type: StunShared.UI.Motion2DInOut/Direction
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Evaluate:
		Accessibility: Public
		Return Type: StunShared.UI.Evaluateable/State
		File Offset 0x035CBCF0
		Ram Offset 0x1835ccef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CBAA0
		Ram Offset 0x1835ccca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: StunShared.UI.Motion2DInOut/Direction
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC080
		Ram Offset 0x1835cd280
		Virtual Method Slot: 65535

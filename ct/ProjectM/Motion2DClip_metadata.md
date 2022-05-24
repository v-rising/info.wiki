Type: StunShared.UI.Motion2DClip:
	Base Class: 
		System.Object

	Interfaces:

	Field: GUID
		Type: System.Byte[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Start
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Curve
		Type: StunShared.UI.Motion2DCurve
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EasingCurve
		Type: StunShared.UI.Motion2DEasings/Curve
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C9560
		Ram Offset 0x1835ca760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Byte[]
			Default Value: 
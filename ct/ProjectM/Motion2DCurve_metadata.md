Type: StunShared.UI.Motion2DCurve:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Field: Curve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x18
		Has Default: False

	Method: DefaultLinear:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DCurve
		File Offset 0x035C95A0
		Ram Offset 0x1835ca7a0
		Virtual Method Slot: 65535

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x035C9810
		Ram Offset 0x1835caa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C9620
		Ram Offset 0x1835ca820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curve
			Type: StunShared.UI.Motion2DCurve
			Default Value: 
		Parameter 1:
			Name: easingCurve
			Type: StunShared.UI.Motion2DEasings/Curve
			Default Value: 
		Parameter 2:
			Name: current
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 3:
			Name: start
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 4:
			Name: end
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 5:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: mask
			Type: StunShared.UI.Motion2DMask
			Default Value: 
	Method: Lerp:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DValues
		File Offset 0x035C9840
		Ram Offset 0x1835caa40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 1:
			Name: end
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 2:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: mask
			Type: StunShared.UI.Motion2DMask
			Default Value: 
	Method: Lerp:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x035C9830
		Ram Offset 0x1835caa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: to
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: t
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535

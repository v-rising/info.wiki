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
		File Offset 0x04CEB8D0
		Ram Offset 0x184cec4d0
		Virtual Method Slot: 65535

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04520980
		Ram Offset 0x184521580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEB950
		Ram Offset 0x184cec550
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
		File Offset 0x04CEBB40
		Ram Offset 0x184cec740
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
		File Offset 0x02EC7760
		Ram Offset 0x182ec8360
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
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535

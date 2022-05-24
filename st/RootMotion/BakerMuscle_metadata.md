Type: RootMotion.BakerMuscle:
	Base Class: 
		System.Object

	Interfaces:

	Field: curve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x10
		Has Default: False

	Field: muscleIndex
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: propertyName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3C060
		Ram Offset 0x183a3cc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: muscleIndex
			Type: System.Int32
			Default Value: 
	Method: MuscleNameToPropertyName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x03A3B3F0
		Ram Offset 0x183a3bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: n
			Type: System.String
			Default Value: 
	Method: MultiplyLength:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3A510
		Ram Offset 0x183a3b110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curve
			Type: UnityEngine.AnimationCurve
			Default Value: 
		Parameter 1:
			Name: mlp
			Type: System.Single
			Default Value: 
	Method: SetCurves:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3BE40
		Ram Offset 0x183a3ca40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
		Parameter 1:
			Name: maxError
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: lengthMlp
			Type: System.Single
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3BDE0
		Ram Offset 0x183a3c9e0
		Virtual Method Slot: 65535

	Method: SetKeyframe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3C000
		Ram Offset 0x183a3cc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: muscles
			Type: System.Single[]
			Default Value: 
	Method: SetLoopFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3C050
		Ram Offset 0x183a3cc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
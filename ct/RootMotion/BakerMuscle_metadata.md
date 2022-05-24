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
		File Offset 0x05169120
		Ram Offset 0x18516a320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: muscleIndex
			Type: System.Int32
			Default Value: 
	Method: MuscleNameToPropertyName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x051684B0
		Ram Offset 0x1851696b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: n
			Type: System.String
			Default Value: 
	Method: MultiplyLength:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x051675D0
		Ram Offset 0x1851687d0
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
		File Offset 0x05168F00
		Ram Offset 0x18516a100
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
		File Offset 0x05168EA0
		Ram Offset 0x18516a0a0
		Virtual Method Slot: 65535

	Method: SetKeyframe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x051690C0
		Ram Offset 0x18516a2c0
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
		File Offset 0x05169110
		Ram Offset 0x18516a310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
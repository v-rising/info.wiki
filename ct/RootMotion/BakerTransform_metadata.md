Type: RootMotion.BakerTransform:
	Base Class: 
		System.Object

	Interfaces:

	Field: transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: posX
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x18
		Has Default: False

	Field: posY
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x20
		Has Default: False

	Field: posZ
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x28
		Has Default: False

	Field: rotX
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rotY
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x38
		Has Default: False

	Field: rotZ
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x40
		Has Default: False

	Field: rotW
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x48
		Has Default: False

	Field: relativePath
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: recordPosition
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: relativePosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: isRootNode
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: relativeRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x6C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05169F90
		Ram Offset 0x18516b190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: recordPosition
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: isRootNode
			Type: System.Boolean
			Default Value: 
	Method: SetRelativeSpace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05169F70
		Ram Offset 0x18516b170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: SetCurves:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05169A60
		Ram Offset 0x18516ac60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: AddRootMotionCurves:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051694B0
		Ram Offset 0x18516a6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05169910
		Ram Offset 0x18516ab10
		Virtual Method Slot: 65535

	Method: ReduceKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05169790
		Ram Offset 0x18516a990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxError
			Type: System.Single
			Default Value: 
	Method: SetKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05169D50
		Ram Offset 0x18516af50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: AddLoopFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x051691E0
		Ram Offset 0x18516a3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
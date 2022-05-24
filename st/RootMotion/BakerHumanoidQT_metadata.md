Type: RootMotion.BakerHumanoidQT:
	Base Class: 
		System.Object

	Interfaces:

	Field: transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Qx
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Qy
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Qz
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Qw
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Tx
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Ty
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Tz
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: rotX
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x50
		Has Default: False

	Field: rotY
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x58
		Has Default: False

	Field: rotZ
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x60
		Has Default: False

	Field: rotW
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x68
		Has Default: False

	Field: posX
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x70
		Has Default: False

	Field: posY
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x78
		Has Default: False

	Field: posZ
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x80
		Has Default: False

	Field: goal
		Type: UnityEngine.AvatarIKGoal
		Offset in Defining Type: 0x88
		Has Default: False

	Field: lastQ
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: lastQSet
		Type: System.Boolean
		Offset in Defining Type: 0x9C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3B270
		Ram Offset 0x183a3be70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3B0C0
		Ram Offset 0x183a3bcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
		Parameter 2:
			Name: name
			Type: System.String
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3A5D0
		Ram Offset 0x183a3b1d0
		Virtual Method Slot: 65535

	Method: SetIKKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3ABF0
		Ram Offset 0x183a3b7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: avatar
			Type: UnityEngine.Avatar
			Default Value: 
		Parameter 2:
			Name: humanScale
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: bodyPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: bodyRotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: SetKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3AEE0
		Ram Offset 0x183a3bae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: MoveLastKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3A470
		Ram Offset 0x183a3b070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: SetLoopFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3B030
		Ram Offset 0x183a3bc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: MoveLastKeyframe:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3A3E0
		Ram Offset 0x183a3afe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: curve
			Type: UnityEngine.AnimationCurve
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
		File Offset 0x03A3A740
		Ram Offset 0x183a3b340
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
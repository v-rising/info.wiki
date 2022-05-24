Type: MagicaCloth.GizmoUtility:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: ColorDynamic
		Type: UnityEngine.Color
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ColorKinematic
		Type: UnityEngine.Color
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: ColorInvalid
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: ColorCollider
		Type: UnityEngine.Color
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: ColorNonSelectedCollider
		Type: UnityEngine.Color
		Offset in Defining Type: 0x40
		Has Default: False

	Static Field: ColorTriangle
		Type: UnityEngine.Color
		Offset in Defining Type: 0x50
		Has Default: False

	Static Field: ColorStructLine
		Type: UnityEngine.Color
		Offset in Defining Type: 0x60
		Has Default: False

	Static Field: ColorBendLine
		Type: UnityEngine.Color
		Offset in Defining Type: 0x70
		Has Default: False

	Static Field: ColorNearLine
		Type: UnityEngine.Color
		Offset in Defining Type: 0x80
		Has Default: False

	Static Field: ColorRotationLine
		Type: UnityEngine.Color
		Offset in Defining Type: 0x90
		Has Default: False

	Static Field: ColorAdjustLine
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA0
		Has Default: False

	Static Field: ColorAirLine
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Static Field: ColorBasePosition
		Type: UnityEngine.Color
		Offset in Defining Type: 0xC0
		Has Default: False

	Static Field: ColorDirectionMoveLimit
		Type: UnityEngine.Color
		Offset in Defining Type: 0xD0
		Has Default: False

	Static Field: ColorPenetration
		Type: UnityEngine.Color
		Offset in Defining Type: 0xE0
		Has Default: False

	Static Field: ColorCollisionNormal
		Type: UnityEngine.Color
		Offset in Defining Type: 0xF0
		Has Default: False

	Static Field: ColorVelocity
		Type: UnityEngine.Color
		Offset in Defining Type: 0x100
		Has Default: False

	Static Field: ColorDeformerPoint
		Type: UnityEngine.Color
		Offset in Defining Type: 0x110
		Has Default: False

	Static Field: ColorDeformerPointRange
		Type: UnityEngine.Color
		Offset in Defining Type: 0x120
		Has Default: False

	Static Field: ColorWind
		Type: UnityEngine.Color
		Offset in Defining Type: 0x130
		Has Default: False

	Method: DrawWireCapsule:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA6890
		Ram Offset 0x181fa7490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: scl
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: ldir
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: lup
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 5:
			Name: length
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: startRadius
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: endRadius
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: resetMatrix
			Type: System.Boolean
			Default Value: True
	Method: DrawWireSphere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA7340
		Ram Offset 0x181fa7f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: scl
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: drawSphere
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: drawAxis
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: resetMatrix
			Type: System.Boolean
			Default Value: True
	Method: DrawWireCube:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA7200
		Ram Offset 0x181fa7e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: size
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: resetMatrix
			Type: System.Boolean
			Default Value: True
	Method: DrawWireCone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA6DE0
		Ram Offset 0x181fa79e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: div
			Type: System.Int32
			Default Value: 8
	Method: DrawWireArrow:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA6470
		Ram Offset 0x181fa7070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: size
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: cross
			Type: System.Boolean
			Default Value: False
	Method: DrawAxis:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA61A0
		Ram Offset 0x181fa6da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rot
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: size
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: resetMatrix
			Type: System.Boolean
			Default Value: True
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA7660
		Ram Offset 0x181fa8260
		Virtual Method Slot: 65535

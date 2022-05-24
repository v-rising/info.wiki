Type: MagicaCloth.MagicaCapsuleCollider:
	Base Class: 
		MagicaCloth.ColliderComponent

	Interfaces:

	Nested Types:
		MagicaCloth.MagicaCapsuleCollider/Axis

	Field: axis
		Type: MagicaCloth.MagicaCapsuleCollider/Axis
		Offset in Defining Type: 0x38
		Has Default: False

	Field: length
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: startRadius
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: endRadius
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x01044BC0
		Ram Offset 0x1810457c0
		Virtual Method Slot: 4

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FB3B90
		Ram Offset 0x181fb4790
		Virtual Method Slot: 65535

	Method: DataUpdate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01FB3590
		Ram Offset 0x181fb4190
		Virtual Method Slot: 17

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FB3960
		Ram Offset 0x181fb4560
		Virtual Method Slot: 6

	Method: get_AxisMode:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaCapsuleCollider/Axis
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: set_AxisMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3BF0
		Ram Offset 0x181fb47f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaCapsuleCollider/Axis
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCE20
		Ram Offset 0x1811dda20
		Virtual Method Slot: 65535

	Method: set_Length:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3C10
		Ram Offset 0x181fb4810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_StartRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A7D040
		Ram Offset 0x181a7dc40
		Virtual Method Slot: 65535

	Method: set_StartRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3C20
		Ram Offset 0x181fb4820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_EndRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCFB0
		Ram Offset 0x1811ddbb0
		Virtual Method Slot: 65535

	Method: set_EndRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3C00
		Ram Offset 0x181fb4800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: CreateColliderParticleReal:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x01FB3400
		Ram Offset 0x181fb4000
		Virtual Method Slot: 19

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: GetCapsuleFlag:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x01FB3940
		Ram Offset 0x181fb4540
		Virtual Method Slot: 65535

	Method: GetLocalDir:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01FB3A90
		Ram Offset 0x181fb4690
		Virtual Method Slot: 65535

	Method: GetLocalUp:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01FB3AE0
		Ram Offset 0x181fb46e0
		Virtual Method Slot: 65535

	Method: GetScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01FB3B20
		Ram Offset 0x181fb4720
		Virtual Method Slot: 65535

	Method: CalcNearPoint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FB2B60
		Ram Offset 0x181fb3760
		Virtual Method Slot: 18

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: p
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: dir
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: d
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: skinning
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3BD0
		Ram Offset 0x181fb47d0
		Virtual Method Slot: 65535

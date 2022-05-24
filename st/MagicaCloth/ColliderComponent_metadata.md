Type: MagicaCloth.ColliderComponent:
	Base Class: 
		MagicaCloth.ParticleComponent

	Interfaces:

	Field: isGlobal
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: center
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: get_Center:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01A348C0
		Ram Offset 0x181a354c0
		Virtual Method Slot: 65535

	Method: set_Center:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0010
		Ram Offset 0x181fa0c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F9FE20
		Ram Offset 0x181fa0a20
		Virtual Method Slot: 12

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F9FA10
		Ram Offset 0x181fa0610
		Virtual Method Slot: 13

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01F9F9C0
		Ram Offset 0x181fa05c0
		Virtual Method Slot: 6

	Method: CalcNearPoint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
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
	Method: CalcLocalPos:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01F9F7D0
		Ram Offset 0x181fa03d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: CalcLocalDir:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01F9F760
		Ram Offset 0x181fa0360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dir
			Type: UnityEngine.Vector3
			Default Value: 
	Method: CreateColliderParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x01F9F920
		Ram Offset 0x181fa0520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: RemoveColliderParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9FEB0
		Ram Offset 0x181fa0ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: CreateColliderParticleReal:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 19

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FA0000
		Ram Offset 0x181fa0c00
		Virtual Method Slot: 65535

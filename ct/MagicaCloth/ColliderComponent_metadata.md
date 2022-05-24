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
		File Offset 0x035F1530
		Ram Offset 0x1835f2730
		Virtual Method Slot: 65535

	Method: set_Center:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0C8A0
		Ram Offset 0x183b0daa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0C6B0
		Ram Offset 0x183b0d8b0
		Virtual Method Slot: 12

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0C2A0
		Ram Offset 0x183b0d4a0
		Virtual Method Slot: 13

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B0C250
		Ram Offset 0x183b0d450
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
		File Offset 0x03B0C060
		Ram Offset 0x183b0d260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: CalcLocalDir:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03B0BFF0
		Ram Offset 0x183b0d1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dir
			Type: UnityEngine.Vector3
			Default Value: 
	Method: CreateColliderParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03B0C1B0
		Ram Offset 0x183b0d3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: RemoveColliderParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0C740
		Ram Offset 0x183b0d940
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
		File Offset 0x03B0C890
		Ram Offset 0x183b0da90
		Virtual Method Slot: 65535

Type: MagicaCloth.MagicaSphereCollider:
	Base Class: 
		MagicaCloth.ColliderComponent

	Interfaces:

	Field: radius
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x012D2DE0
		Ram Offset 0x1812d3fe0
		Virtual Method Slot: 4

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B203E0
		Ram Offset 0x183b215e0
		Virtual Method Slot: 65535

	Method: DataUpdate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03D3D070
		Ram Offset 0x183d3e270
		Virtual Method Slot: 17

	Method: get_Radius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01E0AA30
		Ram Offset 0x181e0bc30
		Virtual Method Slot: 65535

	Method: set_Radius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3D3D0
		Ram Offset 0x183d3e5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D3D320
		Ram Offset 0x183d3e520
		Virtual Method Slot: 6

	Method: CreateColliderParticleReal:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03D3CF00
		Ram Offset 0x183d3e100
		Virtual Method Slot: 19

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: GetScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3D390
		Ram Offset 0x183d3e590
		Virtual Method Slot: 65535

	Method: CalcNearPoint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D3CD00
		Ram Offset 0x183d3df00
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
		File Offset 0x03D3D3C0
		Ram Offset 0x183d3e5c0
		Virtual Method Slot: 65535

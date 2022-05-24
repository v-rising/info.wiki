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
		File Offset 0x000CA970
		Ram Offset 0x1800cb570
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
		File Offset 0x021F38B0
		Ram Offset 0x1821f44b0
		Virtual Method Slot: 17

	Method: get_Radius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0082E5D0
		Ram Offset 0x18082f1d0
		Virtual Method Slot: 65535

	Method: set_Radius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F3C10
		Ram Offset 0x1821f4810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x021F3B60
		Ram Offset 0x1821f4760
		Virtual Method Slot: 6

	Method: CreateColliderParticleReal:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x021F3740
		Ram Offset 0x1821f4340
		Virtual Method Slot: 19

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: GetScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x021F3BD0
		Ram Offset 0x1821f47d0
		Virtual Method Slot: 65535

	Method: CalcNearPoint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x021F3540
		Ram Offset 0x1821f4140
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
		File Offset 0x021F3C00
		Ram Offset 0x1821f4800
		Virtual Method Slot: 65535

Type: MagicaReductionMesh.ReductionMesh:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaReductionMesh.ReductionMesh/ReductionWeightMode

	Field: <WeightMode>k__BackingField
		Type: MagicaReductionMesh.ReductionMesh/ReductionWeightMode
		Offset in Defining Type: 0x10
		Has Default: False

	Field: meshData
		Type: MagicaReductionMesh.MeshData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: reductionData
		Type: MagicaReductionMesh.ReductionData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: debugData
		Type: MagicaReductionMesh.DebugData
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_WeightMode:
		Accessibility: Public
		Return Type: MagicaReductionMesh.ReductionMesh/ReductionWeightMode
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_WeightMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaReductionMesh.ReductionMesh/ReductionWeightMode
			Default Value: 
	Method: get_MeshData:
		Accessibility: Public
		Return Type: MagicaReductionMesh.MeshData
		File Offset 0x01A7F200
		Ram Offset 0x181a7fe00
		Virtual Method Slot: 65535

	Method: get_ReductionData:
		Accessibility: Public
		Return Type: MagicaReductionMesh.ReductionData
		File Offset 0x01A7F240
		Ram Offset 0x181a7fe40
		Virtual Method Slot: 65535

	Method: get_DebugData:
		Accessibility: Public
		Return Type: MagicaReductionMesh.DebugData
		File Offset 0x01A7F1C0
		Ram Offset 0x181a7fdc0
		Virtual Method Slot: 65535

	Method: AddMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7EC80
		Ram Offset 0x181a7f880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isSkinning
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 2:
			Name: bones
			Type: System.Collections.Generic.List`1<UnityEngine.Transform>
			Default Value: 
		Parameter 3:
			Name: bindPoseList
			Type: UnityEngine.Matrix4x4[]
			Default Value: 
		Parameter 4:
			Name: boneWeightList
			Type: UnityEngine.BoneWeight[]
			Default Value: 
	Method: AddMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7E960
		Ram Offset 0x181a7f560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ren
			Type: UnityEngine.Renderer
			Default Value: 
	Method: AddMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7E8E0
		Ram Offset 0x181a7f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: posList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 2:
			Name: norList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: tanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector4>
			Default Value: 
		Parameter 4:
			Name: uvList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector2>
			Default Value: 
		Parameter 5:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: Reduction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7ED50
		Ram Offset 0x181a7f950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zeroRadius
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: polygonLength
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: createTetra
			Type: System.Boolean
			Default Value: 
	Method: GetFinalData:
		Accessibility: Public
		Return Type: MagicaReductionMesh.FinalData
		File Offset 0x01A7ED00
		Ram Offset 0x181a7f900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7F0F0
		Ram Offset 0x181a7fcf0
		Virtual Method Slot: 65535

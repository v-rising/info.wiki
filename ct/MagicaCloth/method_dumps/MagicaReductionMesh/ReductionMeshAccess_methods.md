Type: ReductionMeshAccess


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMeshAccess
	MagicaReductionMesh.MeshData get_MeshData()
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.MeshData meshData = parent.meshData

		meshData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = parent.meshData
		return meshData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMeshAccess
	MagicaReductionMesh.ReductionData get_ReductionData()
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.ReductionData reductionData = parent.reductionData

		reductionData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.ReductionData reductionData2 = parent.reductionData
		return reductionData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMeshAccess
	MagicaReductionMesh.DebugData get_DebugData()
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.DebugData debugData = parent.debugData

		debugData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.DebugData debugData2 = parent.debugData
		return debugData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMeshAccess
	System.Void SetParent(MagicaReductionMesh.ReductionMesh parent)
		this.parent = parent



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMeshAccess
	System.Void .ctor()

		base..ctor()
		return



Type: ChildData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData/ChildData
	System.Int32 get_VertexCount()
		System.Int32 vertexCount = this.vertexCount
		return vertexCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData/ChildData
	System.Int32 GetDataHash()
		System.Int32 vertexCount = this.vertexCount
		System.Int32 childDataHash = this.childDataHash

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(vertexCount) //(Object data)
		dataHash += childDataHash
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData/ChildData
	System.Void .ctor()

		base..ctor()
		return



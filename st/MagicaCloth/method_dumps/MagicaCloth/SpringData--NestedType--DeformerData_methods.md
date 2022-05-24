Type: DeformerData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData/DeformerData
	System.Int32 get_UseVertexCount()
		System.Int32[] useVertexIndexList = this.useVertexIndexList

		if (useVertexIndexList == 0)
		    return useVertexIndexList
		endif
        
		System.Int32 length = useVertexIndexList.Length
		return length



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData/DeformerData
	System.Int32 GetDataHash()
		System.Int32 vertexCount = this.vertexCount
		System.Int32 deformerDataHash = this.deformerDataHash

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(vertexCount) //(Object data)
		System.Int32[] useVertexIndexList = this.useVertexIndexList

		if (useVertexIndexList == 0)
		else
		    System.Int32 length = useVertexIndexList.Length
		endif
        

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash) //(Object data)
		dataHash2 += dataHash
		dataHash2 += deformerDataHash
		return dataHash2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData/DeformerData
	System.Void .ctor()

		base..ctor()
		return



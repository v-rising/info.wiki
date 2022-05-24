Type: SpringData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData
	System.Int32 GetDataHash()
		MagicaCloth.SpringData/DeformerData deformerData = this.deformerData

		if (deformerData != 0)

		    System.Int32 dataHash = deformerData.GetDataHash()
		    return dataHash
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData
	System.Int32 get_UseVertexCount()
		MagicaCloth.SpringData/DeformerData deformerData = this.deformerData

		if (deformerData != 0)

		    System.Int32 useVertexCount = deformerData.UseVertexCount
		    return useVertexCount
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData
	System.Int32 GetVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData
	MagicaCloth.Define/Error VerifyData()

		if ( != 0)
		    ulong local1 = 0
		    return local1
		endif
        
		return 101



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringData
	System.Void .ctor()

		base..ctor()
		return



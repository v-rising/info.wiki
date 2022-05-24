Type: RendererTagAssetCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.RendererTagAssetCollection
	System.Int32 GetMask()
		ProjectM.RendererTagAsset[] rendererTags = this.RendererTags
		ulong local2 = 0

		while (local2 < rendererTags.Length)
		    ProjectM.RendererTagAsset local3 = rendererTags[]
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(local3, local5) //(Object x, Object y)

		    if (boolean == False)

		        System.String string = System.String.Format("RendererTag is missing on {0}", this) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string, this) //(Object message, Object context)
		    else
		        ProjectM.RendererTagAsset[] rendererTags2 = this.RendererTags
		        ProjectM.RendererTagAsset local12 = rendererTags2[]
		    endif
            
		    local2 += 1
		endwhile
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RendererTagAssetCollection
	System.Void .ctor()

		base..ctor()
		return



Type: CloudManager


	Generated Pseudocode:

	Declaring Type: CloudManager
	UnityEngine.Texture2D GetMagentaTexture()
		UnityEngine.Texture2D _MagentaTexture = this._MagentaTexture
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_MagentaTexture, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		    texture2D..ctor()
		    System.Int32 1 = 1

		    texture2D.filterMode = 1
		    System.Int32 1 = 1

		    texture2D.wrapMode = 1

		    texture2D.name = "DefaultMissingCloud"
		    this._MagentaTexture = texture2D

		    [instruction error - managed method being called is null]
		    UnityEngine.Texture2D _MagentaTexture2 = this._MagentaTexture
		    UnityEngine.Color32[] local17 = new UnityEngine.Color32[4]
		    local17[0] = local2
		    local17[0] = local2
		    local17[1] = local2
		    local17[1] = local2

		    _MagentaTexture2.SetPixels32(local17) //(Color32[] colors)
		    UnityEngine.Texture2D _MagentaTexture3 = this._MagentaTexture

		    _MagentaTexture3.Apply()
		endif
        
		UnityEngine.Texture2D _MagentaTexture4 = this._MagentaTexture
		return _MagentaTexture4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CloudManager
	System.Void CheckResourcesAndLogErrors()
		ulong local1 = 0

		UnityEngine.Texture2D texture = this.GetTexture(local1) //(Int32 index)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(texture, local5) //(Object x, Object y)

		if (boolean != False)

		    System.String string = System.String.Format("CloudTexture index {0} is missing in the CloudManager!", local7) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string, this) //(Object message, Object context)
		endif
        
		local1 += 1
		return



	Generated Pseudocode:

	Declaring Type: CloudManager
	UnityEngine.Texture2D GetTextureAndMagentaIfMissing(System.Int32 index)

		UnityEngine.Texture2D texture = this.GetTexture(index) //(Int32 index)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(texture, local5) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Texture2D magentaTexture = this.GetMagentaTexture()
		    return magentaTexture
		endif
        
		return texture



	Generated Pseudocode:

	Declaring Type: CloudManager
	UnityEngine.Texture2D GetTexture(System.Int32 index)
		UnityEngine.Texture2D[] cloudTextures = this.CloudTextures
		System.Int32 length = cloudTextures.Length

		if (length > index)
		    UnityEngine.Texture2D texture2D = cloudTextures[index]
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(texture2D, local6) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Texture2D[] cloudTextures2 = this.CloudTextures
		        UnityEngine.Texture2D texture2D2 = cloudTextures2[index]
		        return texture2D2
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CloudManager
	UnityEngine.Texture2D GetMovingCloudTexture()
		UnityEngine.Texture2D movingCloudTexture = this.MovingCloudTexture
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(movingCloudTexture, local3) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Texture2D magentaTexture = this.GetMagentaTexture()
		    return magentaTexture
		endif
        
		UnityEngine.Texture2D movingCloudTexture2 = this.MovingCloudTexture
		return movingCloudTexture2



	Generated Pseudocode:

	Declaring Type: CloudManager
	System.Void .ctor()
		ulong local1 = 0
		UnityEngine.Texture2D[] local2 = new UnityEngine.Texture2D[local1]
		this.CloudTextures = local2
		this.CloudLayer1Size = 0.03
		this.CloudLayer2Size = 0.07

		base..ctor()
		return



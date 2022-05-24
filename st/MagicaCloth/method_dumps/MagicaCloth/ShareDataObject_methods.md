Type: ShareDataObject


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.Void set_SaveDataHash(System.Int32 value)
		this.dataHash = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.Int32 get_SaveDataHash()
		System.Int32 dataHash = this.dataHash
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.Void set_SaveDataVersion(System.Int32 value)
		this.dataVersion = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.Int32 get_SaveDataVersion()
		System.Int32 dataVersion = this.dataVersion
		return dataVersion



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.Void CreateVerifyData()

		System.Int32 dataHash = this.GetDataHash()
		this.dataHash = dataHash

		System.Int32 version = this.GetVersion()
		this.dataVersion = version
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.String GetInformation()
		return "No information."



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	static T CreateShareData(System.String dataName)

		il2cppMethodInfo.name = dataName
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	static System.Boolean RemoveNullAndDuplication(System.Collections.Generic.List`1<T> data)
		ulong local1 = 0
		ulong local2 = 0

		if (local1 < )

		    if (local1 != 0)
		        local1 += 1
		    endif
            
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	static T Clone(T source)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = boolean.

		    System.String name = source.name

		    boolean.name = name
		    return boolean
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ShareDataObject
	System.Void .ctor()

		base..ctor()
		return



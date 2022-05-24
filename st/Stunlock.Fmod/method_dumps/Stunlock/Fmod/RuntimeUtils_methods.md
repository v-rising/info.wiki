Type: RuntimeUtils


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static System.String GetCommonPlatformPath(System.String path)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(path) //(String value)

		if (isNullOrEmpty == False)

		    System.String string = path.Replace({'92' (constant value of type System.Char)}, null) //(Char oldChar, Char newChar)
		    return string
		endif
        
		return path
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static FMOD.VECTOR ToFMODVector(UnityEngine.Vector3 vec)
		vec.z = local1
		return vec



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static FMOD.ATTRIBUTES_3D To3DAttributes(UnityEngine.Vector3 pos)

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		pos.x = 
		pos. = 
		pos. = 
		return pos



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static FMOD.ATTRIBUTES_3D To3DAttributes(UnityEngine.Transform transform)

		UnityEngine.Vector3 forward = transform.forward

		UnityEngine.Vector3 up = transform.up

		UnityEngine.Vector3 position = transform.position
		transform. = 
		transform.m_CachedPtr = 
		transform. = 
		return transform
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static Stunlock.Fmod.FMODPlatform GetCurrentPlatform()
		return 8



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static System.String GetBankPath(System.String bankName)
		ulong local1 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String extension = System.IO.Path.GetExtension(bankName) //(String path)

		System.Boolean boolean = System.String.op_Inequality(extension, ".bank") //(String a, String b)

		if (boolean != False)
		endif
        

		System.String string = System.String.Format("{0}/{1}", streamingAssetsPath, bankName) //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static System.String GetPluginPath(System.String pluginName)

		System.String string = System.String.Concat(pluginName, ".dll") //(String str0, String str1)
		ulong local3 = 0

		System.String dataPath = UnityEngine.Application.dataPath

		System.String string2 = System.String.Concat(dataPath, "/Plugins/") //(String str0, String str1)

		System.String string3 = System.String.Concat(string2, string) //(String str0, String str1)
		return string3



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static System.Void EnforceLibraryOrder()
		ulong local0 = 0
		ulong local1 = 0

		FMOD.RESULT rESULT = FMOD.Studio.Util.parseID("", local0) //(String idString, Guid& id)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.RuntimeUtils
	static System.Boolean VerifyPlatformLibsExist()
		ulong local0 = 0

		System.String dataPath = UnityEngine.Application.dataPath

		System.String string = System.String.Concat(dataPath, "/Plugins/FMOD/lib/") //(String str0, String str1)

		System.Boolean boolean = System.IO.Path.HasExtension(string) //(String path)

		if (boolean != False)

		    System.Boolean boolean2 = System.IO.File.Exists(string) //(String path)

		    if (boolean2 == False)

		        System.String string2 = System.String.Concat("[FMOD] Unable to locate '", string, "'.") //(String str0, String str1, String str2)

		        UnityEngine.Debug.LogWarning(string2) //(Object message)

		        UnityEngine.Debug.LogWarning("[FMOD] This platform requires verification 'https://fmod.com/profile#permissions' and an additional package from 'https://fmod.com/download'.") //(Object message)
		        ulong local12 = 0
		        return local12
		    endif
            
		    return True



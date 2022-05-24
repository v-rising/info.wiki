Type: VCA


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	FMOD.RESULT getID(System.Guid& id)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	FMOD.RESULT getPath(System.String& path)
		ulong local3 = 0
		path. = local3
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(256) //(Int32 cb)

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.AllocHGlobal(local3) //(Int32 cb)
		intPtr = intPtr2

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		path. = string

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		if (freeHelper != 0)
		endif
        

		if (constant43 != 0)
            goto INSN_18456A104
        endif
		return local29

		INSN_18456A104:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	FMOD.RESULT getVolume(System.Single& volume)
		ulong local2 = 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	FMOD.RESULT getVolume(System.Single& volume, System.Single& finalvolume)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	FMOD.RESULT setVolume(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	static System.Boolean FMOD_Studio_VCA_IsValid(System.IntPtr vca)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	static FMOD.RESULT FMOD_Studio_VCA_GetID(System.IntPtr vca, System.Guid& id)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	static FMOD.RESULT FMOD_Studio_VCA_GetPath(System.IntPtr vca, System.IntPtr path, System.Int32 size, System.Int32& retrieved)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	static FMOD.RESULT FMOD_Studio_VCA_GetVolume(System.IntPtr vca, System.Single& volume, System.Single& finalvolume)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	static FMOD.RESULT FMOD_Studio_VCA_SetVolume(System.IntPtr vca, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.VCA
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11



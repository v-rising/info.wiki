Type: BurstableIdGenerator


	Generated Pseudocode:

	Declaring Type: ProjectM.BurstableIdGenerator
	static ProjectM.BurstableIdGenerator Create()
		System.Int32 4 = 4

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(4) //(Int32 cb)

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<System.Int32>()

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<System.Int32>()
		return intPtr



	Generated Pseudocode:

	Declaring Type: ProjectM.BurstableIdGenerator
	System.Void InitializeState(System.Int32 generatorState)

		[instruction error - managed method being called is null]

		if (IntPtr == 0)

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<System.Int32>()

		    System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<System.Int32>()
		    int322.m_value = generatorState
		    return
		endif
        
		System.NullReferenceException nullReferenceException = new System.NullReferenceException()

		nullReferenceException..ctor("BurstableIdGenerator isn't spawned") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.BurstableIdGenerator
	System.Int32 NewId()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<System.Int32>()

		    System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<System.Int32>()
		    int32 = int322

		    System.Int32 int323 = System.Threading.Interlocked.Increment(int32) //(Int32& location)
		    return int323
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.BurstableIdGenerator
	System.Void Dispose()

		[instruction error - managed method being called is null]

		if (Marshal == 0)

		    System.Runtime.InteropServices.Marshal.FreeHGlobal()
		    return
		endif
        
		return



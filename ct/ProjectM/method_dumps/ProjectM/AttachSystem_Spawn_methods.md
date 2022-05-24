Type: AttachSystem_Spawn


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystem_Spawn
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystem_Spawn
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AttachSystemBase.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant5

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



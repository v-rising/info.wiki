Type: DebugHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugHelper
	static System.Void LogIfNaN(Unity.Mathematics.float3 position, System.Int32 id, System.Boolean isServer, ProjectM.PrefabGUID reference)
		System.Int32 local4 = reference.GuidHash
		System.Single single = position.z

		if ("Position was NaN, Id: {0} IsServer: {1} ReferencePrefab: {2}" <= 0x7F800000)

		    if (single == 0)

		        if (id > 0x7F800000)
		        endif
                

		        System.String string = System.String.Format("Position was NaN, Id: {0} IsServer: {1} ReferencePrefab: {2}", single, single, single) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    ulong local10 = 0
		    ulong local11 = 0
		    ulong local12 = 0

		    if (local12 != 0)
                goto INSN_181FF9ACC
            endif

		    if (local11 != 0)
                goto INSN_181FF9ACC
            endif

		    if (local10 == 0)
                goto INSN_181FF9B56
            endif

		    INSN_181FF9ACC:

		    System.String string2 = System.String.Format("Position was INFINITE, Id: {0} IsServer: {1} ReferencePrefab: {2}", local13, local14, local15) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_181FF9B56:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugHelper
	static System.Void LogIfNaN(Unity.Mathematics.float3 position, System.Int32 id, System.Boolean isServer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID, Unity.Entities.Entity entity)
		System.Single single = position.z

		if ("Position was NaN, Id: {0} IsServer: {1} ReferencePrefab: {2}" <= 0x7F800000)

		    if (single == 0)

		        if (id > 0x7F800000)
		        endif
                

		        System.Boolean boolean = getPrefabGUID.HasComponent()

		        if (boolean != False)

		            ProjectM.PrefabGUID item = getPrefabGUID.Item
		            System.Int32 local9 = item.GuidHash
		        endif
                

		        System.String string = System.String.Format("Position was NaN, Id: {0} IsServer: {1} ReferencePrefab: {2}", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    ulong local14 = 0
		    ulong local15 = 0
		    ulong local16 = 0

		    if (local16 != 0)
                goto INSN_181FF9E0D
            endif

		    if (local15 != 0)
                goto INSN_181FF9E0D
            endif

		    if (local14 == 0)
                goto INSN_181FF9EC2
            endif

		    INSN_181FF9E0D:

		    System.Boolean boolean2 = getPrefabGUID.HasComponent(local14) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_181FF9E39
            endif

		    ProjectM.PrefabGUID item2 = getPrefabGUID.Item
		    System.Int32 local20 = item2.GuidHash

		    INSN_181FF9E39:

		    System.String string2 = System.String.Format("Position was INFINITE, Id: {0} IsServer: {1} ReferencePrefab: {2}", local21, local22, local23) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_181FF9EC2:
		    return



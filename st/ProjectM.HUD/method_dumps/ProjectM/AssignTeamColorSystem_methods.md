Type: AssignTeamColorSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._LocalPlayerQuery = constant21
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 88 = 88
		ulong local4 = 0
		System.Int64 local5 = 336
		ulong local6 = 0
		System.Int64 local7 = 336
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 288
		System.Int64 local11 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local12 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache local14 = local12.m_Cache
		ulong local15 = 0

		Unity.Entities.Entity local16 = this.GetLocalPlayer()
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local17 = 0

		ProjectM.TeamChecker local18 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local19 = local18._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	Unity.Entities.Entity GetLocalPlayer()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local2)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_18072CB7C
            endif

		    if (local12 == 0)
                goto INSN_18072CB6A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_18072CB6A
            endif
		    return local2

		    INSN_18072CB6A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_18072CB7C:



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		if (constant13 == 0)
		endif
        
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>GetLocalTeam_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetLocalTeam", {'constant45' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetLocalTeam_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 3
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AssignTeamColor>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.HealthBarHUD>()
		local25[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local25[2] = componentType5
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>SetHealthBarHudColor_entityQuery = constant70
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local32 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local32, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant80 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetHealthBarHudColor", {'constant80' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetHealthBarHudColor_profilerMarker = intPtr2
		System.Int64 local39 = 1
		Unity.Entities.EntityQueryDesc[] local40 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local40[0] = entityQueryDesc3
		System.Int64 local43 = 3
		Unity.Entities.ComponentType[] local44 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AssignTeamColor>()
		local44[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterHUD>()
		local44[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local44[2] = componentType8
		entityQueryDesc3.All = local44

		[instruction error - managed method being called is null]
		this.<>SetCharacterHudColor_entityQuery = constant105
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local51 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local51, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetCharacterHudColor.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetCharacterHudColor.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetCharacterHudColor.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local55 = 0
		ulong local56 = 0
		System.Int32 constant115 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetCharacterHudColor", {'constant115' (constant value of type System.UInt16)}, local55, local56) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetCharacterHudColor_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetLocalTeam_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetHealthBarHudColor_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AssignTeamColor>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.HealthBarHUD>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetCharacterHudColor_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AssignTeamColor>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterHUD>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	static System.Void Initialize$<>c__DisplayClass_GetLocalTeam_RunWithoutJobSystem_000000FE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	static System.Void Initialize$<>c__DisplayClass_SetHealthBarHudColor_RunWithoutJobSystem_00000107$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem
	static System.Void Initialize$<>c__DisplayClass_SetCharacterHudColor_RunWithoutJobSystem_00000110$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



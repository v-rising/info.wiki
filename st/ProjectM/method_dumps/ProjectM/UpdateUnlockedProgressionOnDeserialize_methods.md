Type: UpdateUnlockedProgressionOnDeserialize


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ProgressionDependencySystem existingSystem2 = world2.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._LocalUserAccessor = constant14
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 728
		ulong local5 = 0
		System.Int64 local6 = 728
		ulong local7 = 0
		ulong local8 = 0

		Unity.Entities.EntityManager local9 = base.EntityManager
		ProjectM.ProgressionDependencySystem local10 = this._ProgressionDependencySystem
		ProjectM.PrefabCollectionSystem local11 = this._PrefabCollectionSystem

		ProjectM.ProgressionUtility/UpdateUnlockedJobData local12 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		System.Int32 5 = 5
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> local13 = local12.ProgressionDependencyMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> local14 = local12.ProgressionUserContentFlagsDependencyMap
		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> local15 = local12.ProgressionBookRecipesFromEntity
		  = local12.



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.UpdateUnlockedProgressionOnDeserialize.<>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_UserChanged_From()
		this.<>UpdateUnlockedProgressionOnDeserialize_UserChanged_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUnlockedProgressionOnDeserialize_UserChanged", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUnlockedProgressionOnDeserialize_UserChanged_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.UpdateUnlockedProgressionOnDeserialize.<>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_ProgressionChanged_From()
		this.<>UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_entityQuery = constant23
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant33 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUnlockedProgressionOnDeserialize_ProgressionChanged", {'constant33' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_UserChanged_From(Unity.Entities.ComponentSystemBase componentSystem)
		ulong local1 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[0]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local5[1] = componentType2
		entityQueryDesc.All = local5
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.User>()
		local10[0] = componentType3

		.SetChangedVersionFilter(local10) //(ComponentType[] componentType)
		componentSystem. = local9
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_ProgressionChanged_From(Unity.Entities.ComponentSystemBase componentSystem)
		ulong local1 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[0]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnlockedProgressionElement>()
		local5[0] = componentType
		entityQueryDesc.All = local5
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnlockedProgressionElement>()
		local9[0] = componentType2

		.SetChangedVersionFilter(local9) //(ComponentType[] componentType)
		componentSystem. = local8
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	static System.Void Initialize$<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged_RunWithoutJobSystem_00000F5B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateUnlockedProgressionOnDeserialize
	static System.Void Initialize$<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_RunWithoutJobSystem_00000F64$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



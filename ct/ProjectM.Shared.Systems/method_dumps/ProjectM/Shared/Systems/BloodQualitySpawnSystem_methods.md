Type: BloodQualitySpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollectionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem
	System.Void OnUpdate()
		System.Int32 96 = 96
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.CurveCollectionSystem _CurveCollectionSystem = this._CurveCollectionSystem

		[instruction error - managed method being called is null]
		ulong local7 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant25 == 0)

		    .WriteToDisplayClass()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem
	System.Int32 GetLevelChangeFromBloodQuality(System.Single bloodQuality)
		return 10
		return 4
		return 2
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Shared.Systems.BloodQualitySpawnSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant14 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant14' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.RandomBloodTypeBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.BloodConsumeSource>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitLevel>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



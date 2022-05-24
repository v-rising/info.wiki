Type: MultiplyAbsorbCapByUnitStatsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameSettings = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem
	System.Void OnUpdate()

		T singleton = .GetSingleton()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant27 == 0)

		    .WriteToDisplayClass()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem
	System.Single GetSiegeWeaponAbsorbCap(ProjectM.SiegeWeaponHealth siegeWeaponHealth)

		if (siegeWeaponHealth != constant1)

		    if (siegeWeaponHealth != constant1)

		        if (siegeWeaponHealth != constant1)

		            if (siegeWeaponHealth != constant1)

		                if (siegeWeaponHealth == constant2)
		                    return constant3
		                endif
                        
		                return constant4
		            endif
                    
		            return constant5
		        endif
                
		        return constant6
		    endif
            
		    return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.MultiplyAbsorbCapByUnitStatsSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant14 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant14' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbsorbBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MultiplyAbsorbCapBySpellPower>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.IncreaseAbsorbCapByMaxHealth>()
		local8[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SiegeWeaponAbsorbCapByServerSettings>()
		local8[2] = componentType6
		entityQueryDesc.Any = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant44
		return componentSystem
		throw new System.NullReferenceException()



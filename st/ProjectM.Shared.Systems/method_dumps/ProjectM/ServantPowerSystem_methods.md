Type: ServantPowerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 120 = 120
		ulong local4 = 0
		System.Int32 112 = 112
		ProjectM.CurveCollectionSystem _CurveCollection = this._CurveCollection

		[instruction error - managed method being called is null]

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeaponLevelSource> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.WeaponLevelSource>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevelSource> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ArmorLevelSource>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevelSource> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpellLevelSource>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateServantPower_entityQuery = this.<>UpdateServantPower_entityQuery
		ulong local27 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateServantPower_profilerMarker = this.<>UpdateServantPower_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower>()
		System.Int64 local33 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant35 != 0)
            goto INSN_180F9FD55
        endif

		if (local33 == 0)
            goto INSN_180F9FC44
        endif
		System.UInt32 local35 = local33 - 1

		INSN_180F9FC44:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant48 != 0)
            goto INSN_180F9FD60
        endif
		return
		throw new System.NullReferenceException()

		INSN_180F9FD55:

		INSN_180F9FD60:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	static System.Single GetItemLevel(ProjectM.NetworkedEntity& itemEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeaponLevelSource>& weaponLevels, Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevelSource>& armorLevels, Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevelSource>& spellLevels)
		Unity.Entities.Entity _Entity = itemEntity._Entity
		  = weaponLevels.

		System.Boolean boolean = .HasComponent(_Entity) //(Entity entity)

		if (boolean == False)
		      = armorLevels.

		    System.Boolean boolean2 = .HasComponent(_Entity) //(Entity entity)

		    if (boolean2 == False)
		          = spellLevels.

		        System.Boolean boolean3 = .HasComponent(_Entity) //(Entity entity)

		        if (boolean3 == False)
		        else
		              = spellLevels.

		            ProjectM.SpellLevelSource item = .Item
		        else
		              = armorLevels.

		            ProjectM.ArmorLevelSource item2 = .Item
		        else
		              = weaponLevels.

		            ProjectM.WeaponLevelSource item3 = .Item
		        endif
                
		    endif
            
		    return constant22



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServantPower>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitLevel>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantEquipment>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>UpdateServantPower_entityQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateServantPower", {'constant43' (constant value of type System.UInt16)}, local18, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateServantPower_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.ServantPowerSystem.<>GetEntityQuery_ForUpdateServantHealthAndDamage_From()
		ulong local24 = 0
		System.Int32 constant45 = 1
		ulong local25 = 0
		this.<>UpdateServantHealthAndDamage_entityQuery = constant46

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateServantHealthAndDamage", {'constant45' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateServantHealthAndDamage_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateServantPower_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServantPower>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitLevel>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantEquipment>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateServantHealthAndDamage_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Health>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitStats>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantPower>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantPowerConstants>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateServantPower_RunWithoutJobSystem_0000002E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



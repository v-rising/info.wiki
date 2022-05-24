Type: CombatMusicSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		ulong local4 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client
	System.Void OnUpdate()
		System.Int32 80 = 80
		ulong local4 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize(this, local4) //(CombatMusicSystem_Client componentSystem, <>c__DisplayClass4_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant15 == 0)
		    ulong local18 = 0

		    .WriteToDisplayClass(local4) //(<>c__DisplayClass4_0& displayClass)

		    System.Boolean isInitialized = .IsInitialized

		    if (isInitialized != False)
		          = isInitialized.
		          = isInitialized.

		        if ( != 0)
		        else
		        endif
                
		        ulong local23 = 0

		        FMOD.RESULT rESULT = .setParameterByName("global_combat_music_outro", local18, local23) //(String name, Single value, Boolean ignoreseekspeed)
		    endif
            
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client
	System.Void DestroyActiveSequenceIfExists(ProjectM.CombatMusicListener_Client& client)

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    ulong local4 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local7 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager, local4, local7) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		    ulong local8 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		    client.ActiveSequenceState = workingSet
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CombatMusicListener_Client>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CombatMusicListener_Shared>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CombatMusicListener_Client>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CombatMusicListener_Shared>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



Type: BloodAltarSystem_StartTrackVBloodUnit_System


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StartTrackVBloodUnit_System
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._InitializeSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.DestroyBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem3 = world3.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.GameDataSystem existingSystem4 = world4.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.PrefabCollectionSystem existingSystem5 = world5.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem5
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StartTrackVBloodUnitEvent>()
		local16[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local16[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant35

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StartTrackVBloodUnit_System
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.SpawnBarrier _InitializeSystem = this._InitializeSystem

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.StartTrackVBloodUnitEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.StartTrackVBloodUnitEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		while (local2 < )
		    local2 += local2
		    System.Int32 0 = 0

		    this.HandleEvent()
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		local2 += 1
		throw new System.MissingMethodException()

		if (constant42 != 0)
            goto INSN_1847B8156
        endif

		if (local2 == 0)
            goto INSN_1847B8118
        endif
		System.Int32 -1 = 4294967295

		if ( != 192)
            goto INSN_1847B8118
        endif

		INSN_1847B8118:
		throw new System.MissingMethodException()

		if (constant49 != 0)
            goto INSN_1847B8161
        endif
		return

		INSN_1847B8156:

		INSN_1847B8161:



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StartTrackVBloodUnit_System
	System.Void HandleEvent(ProjectM.Network.StartTrackVBloodUnitEvent trackVBloodUnitEvent, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 376
		ulong local10 = 0
		ProjectM.PrefabCollectionSystem local11 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local12 = local11._PrefabGuidToEntityMap

		System.Boolean local13 = networkIdToEntityMap.TryGetValue()

		if (local13 != False)
		    ulong local14 = 0

		    Unity.Entities.EntityManager local15 = base.EntityManager

		    System.Boolean local16 = EntityManagerExtensions.TryGetComponentData<ProjectM.BloodAltar>(local15, local14, local7) //(EntityManager entityManager, Entity entity, T& component)

		    if (local16 != False)

		        System.Boolean local17 = local15.TryGetValue(local7, local7) //(TKey key, TValue& item)

		        if (local17 != False)
		            ulong local18 = 0

		            Unity.Entities.EntityManager local20 = base.EntityManager
		            ulong local21 = 0

		            System.Boolean local22 = ProjectM.ClientEventValidation.IsInteractingWithInventory()

		            if (local22 != False)
		                ulong local23 = 0

		                Unity.Entities.EntityManager local24 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.BloodHuntBuffer> local25 = .GetBuffer<ProjectM.BloodHuntBuffer>()

		                System.Int32 local26 = .Length

		                if (local26 > 0)
		                    ProjectM.PrefabGUID local27 = trackVBloodUnitEvent.HuntTarget

		                    ProjectM.BloodHuntBuffer local28 = .Item
		                    ulong local29 = 0
		                    System.Int32 local30 = local27.GuidHash
		                    ProjectM.PrefabGUID local31 = local28.BloodHuntTarget

		                    [instruction error - managed method being called is null]

		                    if (local28 != 0)
                                goto INSN_1847B7AA8
                            endif
		                    local7 += 1

		                    System.Int32 local32 = local31.Length
		                endif
                        
		            endif
                    
		            return

		            INSN_1847B7AA8:
		            ulong local33 = 0

		            ProjectM.BuffUtility/GetBuffComponentsFuncs local34 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		            System.Int64 local35 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StartTrackVBloodUnit_System
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StartTrackVBloodUnit_System
	System.Void OnCreateForCompiler()

		base..ctor()
		return



Type: <>c__DisplayClass_SendOnMissionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.SendOnMissionEvent& startMissionEvent, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.ActiveServantMission>(entityManager, local4, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)
		        ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this2 = this.<>4__this
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>(entityManager2, local16, local5) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean3 != False)

		            System.Boolean boolean4 = .TryGetSyncedEntity(local4) //(Entity& entity)

		            if (boolean4 != False)

		                if (this.skipProgressionCheck == local4)
		                    ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this3 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		                    System.Boolean boolean5 = ProjectM.ProgressionUtility.HasDiscoveredMapZone()

		                    if (boolean5 == False)
                                goto INSN_1847472D2
                            endif
		                else
		                endif
                        
		                ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager
		                System.Boolean skipProgressionCheck = this.skipProgressionCheck
		                Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas = this.mapZoneDatas

		                System.Boolean boolean6 = ProjectM.Shared.Systems.ServantMissionActionSystem.TryGetMissionIdForMapZone()

		                if (boolean6 == False)
                            goto INSN_1847472D2
                        endif

		                [instruction error - managed method being called is null]

		                if (boolean6 != False)
                            goto INSN_1847472D2
                        endif
		                ProjectM.Network.NetworkId servant1 = startMissionEvent.Servant1

		                System.Boolean boolean7 = this.TryGetValue(servant1, local4) //(TKey key, TValue& item)

		                if (boolean7 == False)
                            goto INSN_184746160
                        endif
		                ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this5 = this.<>4__this

		                .Add(local4) //(T& value)

		                INSN_184746160:
		                ProjectM.Network.NetworkId servant2 = startMissionEvent.Servant2

		                System.Boolean boolean8 = this.TryGetValue(servant2, local4) //(TKey key, TValue& item)

		                if (boolean8 == False)
                            goto INSN_1847461A4
                        endif
		                ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this6 = this.<>4__this

		                .Add(local4) //(T& value)

		                INSN_1847461A4:
		                ProjectM.Network.NetworkId servant3 = startMissionEvent.Servant3

		                System.Boolean boolean9 = this.TryGetValue(servant3, local4) //(TKey key, TValue& item)

		                if (boolean9 == False)
                            goto INSN_1847461E8
                        endif
		                ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this7 = this.<>4__this

		                .Add(local4) //(T& value)

		                INSN_1847461E8:
		                ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this8 = this.<>4__this

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean10 = .MoveNext()

		                if (boolean10 == False)
                            goto INSN_1847462AD
                        endif

		                Unity.Entities.Entity current = .Current
		                ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this9 = this.<>4__this

		                Unity.Entities.EntityManager entityManager5 = <>4__this9.EntityManager

		                System.Boolean boolean11 = .HasComponent<ProjectM.ServantData>(current) //(Entity entity)

		                if (boolean11 != False)
                            goto INSN_184746230
                        endif
		                local4 += 1

		                INSN_1847462AD:
		                local4 += 1
		                ulong local54 = 0

		                .Dispose()

		                if (constant103 != 0)
                            goto INSN_18474730B
                        endif

		                if (local4 == 0)
                            goto INSN_184746328
                        endif
		                System.Int32 -1 = 4294967295

		                if (constant105 == 0x6CD)
                            goto INSN_1847472D2
                        endif

		                INSN_184746328:

		                System.Boolean boolean12 = .ValidateThroneAndServants()

		                if (boolean12 == False)
                            goto INSN_1847472D2
                        endif

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                System.Boolean boolean13 = .MoveNext()

		                if (boolean13 == False)
                            goto INSN_18474669D
                        endif

		                T current2 = .Current
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                [instruction error - managed method being called is null]

		                if (current2 != 0)
                            goto INSN_184746680
                        endif
		                local4 += 96

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                System.Boolean boolean14 = .MoveNext()

		                if (boolean14 == False)
                            goto INSN_1847465F6
                        endif

		                Unity.Entities.Entity current3 = .Current
		                ulong local71 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (current3 == 0)
                            goto INSN_18474653D
                        endif

		                Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		                [instruction error - managed method being called is null]

		                if (syncedEntityOrNull == 0)
                            goto INSN_18474653D
                        endif
		                local55 += 1

		                INSN_18474653D:
		                ulong local77 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (-1 == 0)
                            goto INSN_184746594
                        endif

		                Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		                [instruction error - managed method being called is null]

		                if (syncedEntityOrNull2 == 0)
                            goto INSN_184746594
                        endif
		                local55 += 1

		                INSN_184746594:
		                ulong local83 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (local55 == 0)
                            goto INSN_1847464B0
                        endif

		                Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()

		                [instruction error - managed method being called is null]

		                if (syncedEntityOrNull3 == 0)
                            goto INSN_1847464B0
                        endif
		                local55 += 1

		                INSN_1847465F6:
		                local55 += 1

		                .Dispose()

		                if (constant149 != 0)
                            goto INSN_18474731C
                        endif

		                if (local55 == 0)
                            goto INSN_1847463C0
                        endif
		                System.Int32 local91 = local55 - 1

		                if (constant151 != 0x6CD)
                            goto INSN_184746666
                        endif

		                INSN_184746666:

		                if (constant151 != 641)
                            goto INSN_1847463C0
                        endif

		                INSN_184746680:
		                local91 += 1

		                INSN_18474669D:
		                local91 += 1
		                ulong local94 = 0

		                .Dispose()

		                if (constant157 != 0)
                            goto INSN_18474732C
                        endif

		                if (local91 == 0)
                            goto INSN_184746718
                        endif
		                System.Int32 local95 = local91 - 1
		                local91 = local95

		                if (constant159 == 0x6CD)
                            goto INSN_1847472D2
                        endif
		                if (constant159 == 669) local91 = local95

		                INSN_184746718:
		                 += 96

		                System.Int32 length = .Length

		                if (length == 0)
                            goto INSN_1847472D2
                        endif

		                Unity.Entities.Entity item = .Item

		                Unity.Entities.EntityManager entityManager6 = .EntityManager

		                System.Boolean boolean15 = EntityManagerExtensions.TryGetComponentData<ProjectM.MissionData>(entityManager6, item, local5) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean15 == False)
                            goto INSN_1847472D2
                        endif

		                System.Int32 length2 = entityManager6.Length
		                ulong local102 = 0

		                Unity.Entities.EntityManager entityManager7 = entityManager6.EntityManager
		                  = entityManager6.

		                ProjectM.ServantHelper.GetAllServants()
		                local4 += 112

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator4 = .GetEnumerator()

		                System.Boolean boolean16 = .MoveNext()

		                if (boolean16 == False)
                            goto INSN_184746B5A
                        endif

		                Unity.Entities.Entity current4 = .Current
		                 += 96

		                System.Int32 length3 = .Length

		                if (local94 >= length3)
                            goto INSN_184746880
                        endif
		                 += 96

		                Unity.Entities.Entity item2 = .Item

		                [instruction error - managed method being called is null]

		                if (item2 != 0)
                            goto INSN_184746919
                        endif
		                local94 += 1

		                INSN_184746919:

		                Unity.Entities.EntityManager entityManager8 = item2.EntityManager

		                System.Boolean boolean17 = .HasComponent<ProjectM.Dead>(current4) //(Entity entity)

		                if (boolean17 != False)
                            goto INSN_184746880
                        endif

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator5 = .GetEnumerator()

		                System.Boolean boolean18 = .MoveNext()

		                if (boolean18 == False)
                            goto INSN_184746A08
                        endif

		                T current5 = .Current
		                  = .
		                  = .
		                  = .

		                System.Boolean boolean19 = ProjectM.ServantHelper/ActiveMissionExtensions.ContainsServant()

		                INSN_184746A08:
		                local91 += 1

		                .Dispose()

		                if (constant209 != 0)
                            goto INSN_184747337
                        endif

		                if (local91 == 0)
                            goto INSN_184746A7D
                        endif
		                System.Int32 local125 = local91 - 1
		                local91 = local125
		                if ( == 985) local91 = local125

		                INSN_184746A7D:

		                Unity.Entities.EntityManager entityManager9 = local125.EntityManager

		                System.Boolean boolean20 = ProjectM.InventoryUtilities.TryGetInventory(entityManager9, current4, local5) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		                System.Boolean isInventoryEmpty = ProjectM.InventoryUtilities.IsInventoryEmpty(local5) //(NativeArray`1 inventory)

		                if (isInventoryEmpty == False)
                            goto INSN_184746880
                        endif

		                Unity.Entities.EntityManager entityManager10 = .EntityManager

		                ProjectM.ServantConnectedCoffin componentData = .GetComponentData<ProjectM.ServantConnectedCoffin>()
		                  = componentData.

		                Unity.Entities.EntityManager entityManager11 = .EntityManager

		                ProjectM.ServantCoffinstation componentData2 = .GetComponentData<ProjectM.ServantCoffinstation>()

		                INSN_184746B5A:
		                local91 += 1
		                ulong local139 = 0

		                .Dispose()

		                if (constant229 != 0)
                            goto INSN_184747360
                        endif

		                if (local91 == 0)
                            goto INSN_184746BC7
                        endif
		                System.Int32 local140 = local91 - 1
		                local91 = local140
		                if ( == 0x461) local91 = local140

		                INSN_184746BC7:

		                Unity.Entities.EntityManager entityManager12 = local140.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting> buffer = .GetBuffer<ProjectM.ServantMissionSetting>()

		                System.Boolean boolean21 = ProjectM.ServantHelper.TryGetMissionSetting()

		                if (boolean21 == False)
                            goto INSN_1847472D2
                        endif
		                  =  * .
		                 += 96

		                System.Int32 length4 = .Length

		                if (length4 <= 0)
                            goto INSN_184746CD8
                        endif
		                 += 96
		                ulong local149 = 0

		                Unity.Entities.Entity item3 = .Item

		                INSN_184746CD8:
		                ulong local151 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]
		                  = item3.
		                 += 96

		                System.Int32 length5 = .Length

		                if (length5 <= 1)
                            goto INSN_184746D70
                        endif
		                 += 96
		                System.Int64 local154 = 1

		                Unity.Entities.Entity item4 = .Item

		                INSN_184746D70:
		                ulong local156 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]
		                  = item4.
		                 += 96

		                System.Int32 length6 = .Length

		                if (length6 <= 2)
                            goto INSN_184746E08
                        endif
		                 += 96
		                System.Int64 local159 = 2

		                Unity.Entities.Entity item5 = .Item

		                INSN_184746E08:
		                ulong local161 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]
		                  = item5.

		                System.Int32 int32 = .Add(local4) //(T elem)
		                 += 96

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator6 = .GetEnumerator()

		                System.Boolean boolean22 = .MoveNext()

		                if (boolean22 == False)
                            goto INSN_184747074
                        endif

		                Unity.Entities.Entity current6 = .Current



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas = displayClass.mapZoneDatas
		this.mapZoneDatas = mapZoneDatas
		System.Boolean buildingFloorTerritoryDisabled = displayClass.buildingFloorTerritoryDisabled
		this.buildingFloorTerritoryDisabled = buildingFloorTerritoryDisabled
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = displayClass.prefabMapping
		this.prefabMapping = prefabMapping
		this.servantCoffinList = constant2
		ProjectM.ServerTime serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.Entity servantMissionSettingsEntity = displayClass.servantMissionSettingsEntity
		this.servantMissionSettingsEntity = servantMissionSettingsEntity
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		System.Boolean missionBuffFound = displayClass.missionBuffFound
		this.missionBuffFound = missionBuffFound
		Unity.Entities.Entity missionBuffEntity = displayClass.missionBuffEntity
		this.missionBuffEntity = missionBuffEntity
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Boolean skipProgressionCheck = this.skipProgressionCheck
		displayClass.skipProgressionCheck = skipProgressionCheck
		Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas = this.mapZoneDatas
		displayClass.mapZoneDatas = mapZoneDatas
		System.Boolean buildingFloorTerritoryDisabled = this.buildingFloorTerritoryDisabled
		displayClass.buildingFloorTerritoryDisabled = buildingFloorTerritoryDisabled
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = this.prefabMapping
		displayClass.prefabMapping = prefabMapping
		Unity.Collections.NativeList`1<Unity.Entities.Entity> servantCoffinList = this.servantCoffinList
		displayClass.servantCoffinList = servantCoffinList
		ProjectM.ServerTime serverTime = this.serverTime
		displayClass.serverTime = serverTime
		Unity.Entities.Entity servantMissionSettingsEntity = this.servantMissionSettingsEntity
		displayClass.servantMissionSettingsEntity = servantMissionSettingsEntity
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		System.Boolean missionBuffFound = this.missionBuffFound
		displayClass.missionBuffFound = missionBuffFound
		Unity.Entities.Entity missionBuffEntity = this.missionBuffEntity
		displayClass.missionBuffEntity = missionBuffEntity
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .

		T t2 = .For()

		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob <>c__DisplayClass_SendOnMissionJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_SendOnMissionJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_startMissionEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.ServantMissionActionSystem componentSystem, ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)
		return



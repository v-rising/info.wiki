Type: <>c__DisplayClass_PurchaseProgression


	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.PurchaseProgressionUnlock& progression, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		ulong local5 = 0
		ulong local8 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.UnlockedProgressionElement>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .ContainsKey()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		            .FetchProgressionPointsCost()
		            ulong local23 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		            System.Int64 local25 = 1

		            Unity.Entities.Entity item = .Item

		            System.Int32 length = .Length

		            if (length > 0)

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                System.Boolean boolean4 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>(item) //(Entity entity)

		                if (boolean4 != False)

		                    Unity.Entities.EntityManager entityManager5 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> buffer2 = .GetBuffer<ProjectM.ProgressionBookBlueprintElement>()
		                    ulong local34 = 0

		                    System.Int32 length2 = .Length

		                    if (length2 > 0)

		                        ProjectM.ProgressionBookBlueprintElement item2 = .Item
		                        ProjectM.PrefabGUID local38 = item2.Blueprint

		                        ProjectM.UnlockedProgressionElement item3 = .Item
		                        System.Int32 local41 = local38.GuidHash
		                        ProjectM.PrefabGUID local42 = item3.UnlockedPrefab

		                        [instruction error - managed method being called is null]

		                        if (item3 != 0)
                                    goto INSN_18469C2F9
                                endif
		                        local34 += 1

		                        System.Int32 length3 = .Length
		                    endif
                            

		                    Unity.Entities.EntityManager entityManager6 = .EntityManager

		                    System.Boolean boolean5 = .HasComponent<ProjectM.ProgressionBookRecipeElement>(item) //(Entity entity)

		                    if (boolean5 == False)
                                goto INSN_18469BF82
                            endif

		                    Unity.Entities.EntityManager entityManager7 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> buffer3 = .GetBuffer<ProjectM.ProgressionBookRecipeElement>()
		                    ulong local50 = 0

		                    System.Int32 length4 = .Length

		                    if (length4 <= 0)
                                goto INSN_18469BF82
                            endif

		                    ProjectM.ProgressionBookRecipeElement item4 = .Item
		                    ProjectM.PrefabGUID local53 = item4.Recipe

		                    ProjectM.UnlockedProgressionElement item5 = .Item
		                    System.Int32 local56 = local53.GuidHash
		                    ProjectM.PrefabGUID local57 = item5.UnlockedPrefab

		                    [instruction error - managed method being called is null]

		                    if (item5 != 0)
                                goto INSN_18469C2F9
                            endif
		                    local50 += 1

		                    System.Int32 length5 = local57.Length

		                    INSN_18469BF82:

		                    Unity.Entities.EntityManager entityManager8 = .EntityManager

		                    System.Boolean boolean6 = .HasComponent<ProjectM.ProgressionBookTechElement>(item) //(Entity entity)

		                    if (boolean6 == False)
                                goto INSN_18469C062
                            endif

		                    Unity.Entities.EntityManager entityManager9 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> buffer4 = .GetBuffer<ProjectM.ProgressionBookTechElement>()
		                    ulong local65 = 0

		                    System.Int32 length6 = .Length

		                    if (length6 <= 0)
                                goto INSN_18469C062
                            endif

		                    ProjectM.ProgressionBookTechElement item6 = .Item
		                    ProjectM.PrefabGUID local68 = item6.Tech

		                    ProjectM.UnlockedProgressionElement item7 = .Item
		                    System.Int32 local71 = local68.GuidHash
		                    ProjectM.PrefabGUID local72 = item7.UnlockedPrefab

		                    [instruction error - managed method being called is null]

		                    if (item7 != 0)
                                goto INSN_18469C2F9
                            endif
		                    local65 += 1

		                    System.Int32 length7 = local72.Length

		                    INSN_18469C062:

		                    ProjectM.UnlockedProgressionElement item8 = .Item
		                    ProjectM.PrefabGUID local76 = item8.UnlockedPrefab

		                    [instruction error - managed method being called is null]

		                    if (item8 != 0)
                                goto INSN_18469C2F9
                            endif

		                    ProjectM.UnlockedProgressionElement item9 = .Item
		                    ProjectM.PrefabGUID local79 = item9.UnlockedPrefab

		                    [instruction error - managed method being called is null]
		                    local5 += 1

		                    System.Int32 length8 = .Length
		                endif
                        

		                ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		                Unity.Entities.EntityManager entityManager10 = .EntityManager

		                ProjectM.Experience componentData = .GetComponentData<ProjectM.Experience>()

		                .GetExperienceAndLevel()

		                System.Int32 availableProgressionPointsAtLevel = .GetAvailableProgressionPointsAtLevel(local5) //(Int32 level)

		                if (availableProgressionPointsAtLevel >= local5)
                            goto INSN_18469C19B
                        endif

		                if (constant125 == 0)
                            goto INSN_18469C2F9
                        endif

		                INSN_18469C19B:

		                if (local25 == 0)
                            goto INSN_18469C2F9
                        endif

		                if (constant125 != 0)
                            goto INSN_18469C209
                        endif

		                Unity.Entities.EntityManager entityManager11 = .EntityManager

		                .SetComponentData<ProjectM.Experience>()

		                INSN_18469C209:

		                System.Int32 int32 = .Add()

		                Unity.Entities.EntityManager entityManager12 = .EntityManager

		                ProjectM.Network.User componentData2 = .GetComponentData<ProjectM.Network.User>()
		                  = componentData2.
		                  = componentData2.

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		                 += 64

		                .Add()
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	System.Void ReadFromDisplayClass(ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.UnlockProgressionSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.progressionTree = constant1
		this.prefabLookupMap = prefabLookupMap
		ProjectM.CurveCollection curveCollection = displayClass.curveCollection
		this.curveCollection = curveCollection
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	System.Void WriteToDisplayClass(ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		ProjectM.UI.ProgressionTree progressionTree = this.progressionTree
		displayClass.progressionTree = progressionTree
		displayClass.prefabLookupMap = prefabLookupMap
		ProjectM.CurveCollection curveCollection = this.curveCollection
		displayClass.curveCollection = curveCollection
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.PurchaseProgressionUnlock purchaseProgressionUnlock = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	System.Void ScheduleTimeInitialize(ProjectM.UnlockProgressionSystem componentSystem, ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnlockProgressionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression <>c__DisplayClass_PurchaseProgression = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression>()
		return



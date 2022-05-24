Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)
		ulong local3 = 0
		ulong local5 = 0
		ulong local7 = 0
		ulong local9 = 0
		ulong local10 = 0

		[instruction error - managed method being called is null]

		if (local9 == 0)
		    ProjectM.UI.DangerTextParentSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Dead>()

		    if (boolean == False)
		        ProjectM.UI.DangerTextParentSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_181A08613
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_181A08442
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_181A08379
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_181A08336
                    endif

		            if (this.dangerTextType == local3)

		                [instruction error - managed method being called is null]

		                if (boolean2 != False)
		                    this.dangerTextType = 2
		                endif
                        
		            endif
                    
		            return

		            INSN_181A08336:
		            ProjectM.UI.DangerTextParentSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>(entityManager3, entity, local10) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean3 != False)
		                this.dangerTextType = 4

		                INSN_181A08379:
		                ProjectM.UI.DangerTextParentSystem <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitStats>()

		                if (boolean4 != False)
		                    ProjectM.UI.DangerTextParentSystem <>4__this5 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                    System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.ResistanceData>()

		                    if (boolean5 != False)

		                        System.Single silverCarryStackValueAbsorbed = ProjectM.ResistanceHelper.GetSilverCarryStackValueAbsorbed()
		                        System.Byte stacks = buff.Stacks

		                        if (stacks > boolean5)
		                            this.dangerTextType = 5

		                            INSN_181A08442:
		                            ProjectM.UI.DangerTextParentSystem <>4__this6 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitStats>()

		                            if (boolean6 != False)
		                                ProjectM.UI.DangerTextParentSystem <>4__this7 = this.<>4__this

		                                Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		                                System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.ResistanceData>()

		                                if (boolean7 != False)

		                                    System.Single damageAbsorbVsRadialHoly = ProjectM.ResistanceHelper.GetDamageAbsorbVsRadialHoly()
		                                    ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		                                    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap
		                                    ProjectM.PrefabGUID prefabGUID_HeavyHolyArea = this.prefabGUID_HeavyHolyArea

		                                    Unity.Entities.Entity item = .Item
		                                    ProjectM.UI.DangerTextParentSystem <>4__this8 = this.<>4__this

		                                    Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		                                    System.Boolean boolean8 = .HasComponent<ProjectM.DealDamageOnGameplayEvent>(item) //(Entity entity)

		                                    if (boolean8 != False)
		                                        ProjectM.UI.DangerTextParentSystem <>4__this9 = this.<>4__this

		                                        Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		                                        Unity.Entities.DynamicBuffer`1<ProjectM.DealDamageOnGameplayEvent> buffer = .GetBuffer<ProjectM.DealDamageOnGameplayEvent>()

		                                        System.Int32 length = .Length

		                                        if (length > 0)

		                                            T item2 = .Item
		                                              = .

		                                            if (item2 != 6)
                                                        goto INSN_181A085F7
                                                    endif

		                                            if (_PrefabGuidToEntityMap <= damageAbsorbVsRadialHoly)
                                                        goto INSN_181A085F7
                                                    endif
		                                            this.dangerTextType = item2

		                                            INSN_181A085F7:
		                                            local3 += 1

		                                            System.Int32 length2 = .Length

		                                            INSN_181A08613:
		                                            ProjectM.UI.DangerTextParentSystem <>4__this10 = this.<>4__this

		                                            Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		                                            System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitStats>()

		                                            if (boolean9 != False)
		                                                ProjectM.UI.DangerTextParentSystem <>4__this11 = this.<>4__this

		                                                Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager

		                                                System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.ResistanceData>()

		                                                if (boolean10 != False)

		                                                    System.Single damageAbsorbVsRadialHoly2 = ProjectM.ResistanceHelper.GetDamageAbsorbVsRadialHoly()
		                                                    ProjectM.PrefabCollectionSystem prefabCollectionSystem2 = this.prefabCollectionSystem
		                                                    damageAbsorbVsRadialHoly = damageAbsorbVsRadialHoly2
		                                                    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = prefabCollectionSystem2._PrefabGuidToEntityMap
		                                                    ProjectM.PrefabGUID prefabGUID_HolyArea = this.prefabGUID_HolyArea

		                                                    Unity.Entities.Entity item3 = .Item
		                                                    ProjectM.UI.DangerTextParentSystem <>4__this12 = this.<>4__this

		                                                    Unity.Entities.EntityManager entityManager12 = <>4__this12.EntityManager

		                                                    System.Boolean boolean11 = .HasComponent<ProjectM.DealDamageOnGameplayEvent>(item3) //(Entity entity)

		                                                    if (boolean11 != False)
		                                                        ProjectM.UI.DangerTextParentSystem <>4__this13 = this.<>4__this

		                                                        Unity.Entities.EntityManager entityManager13 = <>4__this13.EntityManager

		                                                        Unity.Entities.DynamicBuffer`1<ProjectM.DealDamageOnGameplayEvent> buffer2 = .GetBuffer<ProjectM.DealDamageOnGameplayEvent>()

		                                                        System.Int32 length3 = .Length

		                                                        if (length3 > 0)

		                                                            T item4 = .Item
		                                                              = .

		                                                            if (item4 != 6)
                                                                        goto INSN_181A087CB
                                                                    endif

		                                                            if (_PrefabGuidToEntityMap2 <= damageAbsorbVsRadialHoly)
                                                                        goto INSN_181A087CB
                                                                    endif
		                                                            this.dangerTextType = 3

		                                                            INSN_181A087CB:
		                                                            local3 += 1

		                                                            System.Int32 length4 = .Length
		                                                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1& displayClass)
		ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.localPlayer = 0
		this.<>4__this = cS$<>8__locals1
		ProjectM.PrefabGUID prefabGUID_HolyArea = displayClass.prefabGUID_HolyArea
		this.prefabGUID_HolyArea = prefabGUID_HolyArea
		this.prefabCollectionSystem = cS$<>8__locals1
		ProjectM.UI.DangerTextType dangerTextType = displayClass.dangerTextType
		this.dangerTextType = dangerTextType
		ProjectM.PrefabGUID prefabGUID_HeavyHolyArea = displayClass.prefabGUID_HeavyHolyArea
		this.prefabGUID_HeavyHolyArea = prefabGUID_HeavyHolyArea
		ProjectM.PrefabGUID prefabGUID_Silver = displayClass.prefabGUID_Silver
		this.prefabGUID_Silver = prefabGUID_Silver
		ProjectM.PrefabGUID prefabGUID_GarlicArea = displayClass.prefabGUID_GarlicArea
		this.prefabGUID_GarlicArea = prefabGUID_GarlicArea
		ProjectM.PrefabGUID prefabGUID_NoBlood = displayClass.prefabGUID_NoBlood
		this.prefabGUID_NoBlood = prefabGUID_NoBlood
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1& displayClass)
		displayClass.CS$<>8__locals1.localPlayer = constant1
		ProjectM.UI.DangerTextParentSystem <>4__this = this.<>4__this
		displayClass.CS$<>8__locals1 = <>4__this
		ProjectM.PrefabGUID prefabGUID_HolyArea = this.prefabGUID_HolyArea
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		displayClass.prefabGUID_HolyArea = prefabGUID_HolyArea
		displayClass.CS$<>8__locals1.prefabCollectionSystem = prefabCollectionSystem
		ProjectM.UI.DangerTextType dangerTextType = this.dangerTextType
		displayClass.dangerTextType = dangerTextType
		ProjectM.PrefabGUID prefabGUID_HeavyHolyArea = this.prefabGUID_HeavyHolyArea
		displayClass.prefabGUID_HeavyHolyArea = prefabGUID_HeavyHolyArea
		ProjectM.PrefabGUID prefabGUID_Silver = this.prefabGUID_Silver
		displayClass.prefabGUID_Silver = prefabGUID_Silver
		ProjectM.PrefabGUID prefabGUID_GarlicArea = this.prefabGUID_GarlicArea
		displayClass.prefabGUID_GarlicArea = prefabGUID_GarlicArea
		ProjectM.PrefabGUID prefabGUID_NoBlood = this.prefabGUID_NoBlood
		displayClass.prefabGUID_NoBlood = prefabGUID_NoBlood
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.UI.DangerTextParentSystem componentSystem, ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DangerTextParentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return



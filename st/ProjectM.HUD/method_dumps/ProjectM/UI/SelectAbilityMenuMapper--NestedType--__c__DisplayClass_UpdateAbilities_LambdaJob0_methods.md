Type: <>c__DisplayClass_UpdateAbilities_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.VBloodAbilityData& vBloodData, ProjectM.PrefabGUID& prefabGuid)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 120 = 120
		ulong local6 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.ManagedAbilityGroupData>()

		if (boolean != False)
		    ProjectM.AbilitySchoolType abilitySchool = vBloodData.AbilitySchool

		    if (this.expectedSchool == abilitySchool)
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		          = local3.

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		        Unity.Entities.Entity userEntity = this.userEntity

		        System.Boolean boolean2 = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager, userEntity, local3) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		        if (boolean2 != False)
		            ProjectM.UI.SelectAbilityMenuMapper <>4__this2 = this.<>4__this

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer = <>4__this2.GetBuffer<ProjectM.UnlockedAbilityElement>()

		            System.Int32 length = .Length

		            if (length > 0)

		                ProjectM.UnlockedAbilityElement item = .Item
		                ProjectM.PrefabGUID local26 = item.UnlockedAbility

		                [instruction error - managed method being called is null]

		                if (item == 0)
		                    local3 += 1

		                    System.Int32 length2 = .Length
		                else
		                endif
                        

		                if (1 != 0)
                            goto INSN_1806759E0
                        endif
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this3 = this.<>4__this
		                ProjectM.UI.SelectAbilityTab _SelectAbilityTab = <>4__this3._SelectAbilityTab
		                UnityEngine.Sprite unknownVBloodAbilityIcon = _SelectAbilityTab.UnknownVBloodAbilityIcon

		                INSN_1806759E0:

		                if (constant44 == 7)
                            goto INSN_1806759F7
                        endif
		                System.Boolean local31 = constant44 == 2
		                local31 += 1

		                INSN_1806759F7:
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this4 = this.<>4__this
		                ProjectM.UI.SelectAbilityTab _SelectAbilityTab2 = <>4__this4._SelectAbilityTab
		                LocalizedText cantSelectAbilitiesText = _SelectAbilityTab2.CantSelectAbilitiesText

		                UnityEngine.GameObject gameObject = cantSelectAbilitiesText.gameObject
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this5 = this.<>4__this

		                Unity.Entities.EntityManager entityManager3 = <>4__this5.EntityManager
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this6 = this.<>4__this
		                ProjectM.UI.SelectAbilityTab _SelectAbilityTab3 = <>4__this6._SelectAbilityTab
		                ProjectM.PrefabGuidComponent vampirePvPBuff = _SelectAbilityTab3.VampirePvPBuff

		                System.Int32 guidHash = vampirePvPBuff.GuidHash

		                System.Boolean boolean3 = ProjectM.BuffUtility.HasBuff()

		                StunShared.UI.UIHelper.SetActive(gameObject, boolean3) //(GameObject gameObject, Boolean isActive)
		                ulong local49 = 0

		                System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local49, boolean3) //(Int32 culture, Boolean bUseUserOverride)
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this7 = this.<>4__this
		                ProjectM.UI.SelectAbilityTab _SelectAbilityTab4 = <>4__this7._SelectAbilityTab
		                System.Int32 selectedActiveAbilityIndex = _SelectAbilityTab4.SelectedActiveAbilityIndex
		                System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry> selectedVBloodAbilityEntries = _SelectAbilityTab4.SelectedVBloodAbilityEntries
		                ulong local55 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = selectedVBloodAbilityEntries._items
		                T t = _items[selectedActiveAbilityIndex]
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this8 = this.<>4__this
		                ProjectM.UI.SelectAbilityTab _SelectAbilityTab5 = <>4__this8._SelectAbilityTab
		                System.Int32 selectedActiveAbilityIndex2 = _SelectAbilityTab5.SelectedActiveAbilityIndex

		                if (selectedActiveAbilityIndex2 == 3)
                            goto INSN_180675B65
                        endif

		                if (selectedActiveAbilityIndex2 == 2)
                            goto INSN_180675B5D
                        endif

		                INSN_180675B5D:

		                INSN_180675B65:
		                System.Int32 120 = 120
		                  = local3.
		                ProjectM.UI.SelectAbilityTab _SelectAbilityTab6 = <>4__this8._SelectAbilityTab

		                [instruction error - managed method being called is null]
		                ulong local65 = 0
		                ulong local67 = 0
		                ProjectM.UI.SelectAbilityMenuMapper <>4__this9 = this.<>4__this

		                if (constant78 == 7)
                            goto INSN_180675C7A
                        endif

		                if (constant78 == 2)
                            goto INSN_180675C6B
                        endif

		                INSN_180675C6B:

		                INSN_180675C7A:
		                System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _UltimateVBloodAbilityEntriesCache = <>4__this9._UltimateVBloodAbilityEntriesCache

		                _UltimateVBloodAbilityEntriesCache.Add(local67) //(T item)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 displayClass)
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = displayClass.<>4__this
		ProjectM.AbilitySchoolType expectedSchool = displayClass.expectedSchool
		this.<>4__this = <>4__this
		this.expectedSchool = expectedSchool
		Unity.Entities.Entity userEntity = displayClass.userEntity
		this.userEntity = userEntity
		Unity.Entities.Entity characterEntity = displayClass.characterEntity
		this.characterEntity = characterEntity
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 displayClass)
		displayClass.gameDataSystem = constant1
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		ProjectM.AbilitySchoolType expectedSchool = this.expectedSchool
		displayClass.<>4__this = <>4__this
		displayClass.expectedSchool = expectedSchool
		Unity.Entities.Entity userEntity = this.userEntity
		displayClass.userEntity = userEntity
		Unity.Entities.Entity characterEntity = this.characterEntity
		displayClass.characterEntity = characterEntity
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.VBloodAbilityData vBloodAbilityData = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(vBloodAbilityData, prefabGUID) //(VBloodAbilityData& vBloodData, PrefabGUID& prefabGuid)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.SelectAbilityMenuMapper componentSystem, ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SelectAbilityMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass27_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0 <>c__DisplayClass_UpdateAbilities_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0>()
		return



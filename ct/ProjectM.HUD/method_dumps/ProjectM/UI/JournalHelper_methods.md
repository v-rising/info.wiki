Type: JournalHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalHelper
	static System.Boolean TryGetAchievementInProgressData(ProjectM.PrefabGUID prefabGuid, System.Collections.Generic.List`1<ProjectM.AchievementEntryData> sortedAchievements, System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> completedAchievements, ProjectM.UI.JournalSettings settings, ProjectM.AchievementInProgressElement& completedAchievementElement, System.Int32& completedAmount, System.Int32& requiredAmount, System.String& colorCode)
		. = 18446744073709551614
		System.Int32 local8 = prefabGuid.GuidHash
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0

		System.Int32 requiredCompletedAmount = ProjectM.UI.JournalHelper.GetRequiredCompletedAmount()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        if (local9 <= 0)
                    goto INSN_1824022D9
                endif

		        INSN_1824022D9:
		        local11 += 1
		    else
		        local11 += 1
		    endif
            

		    .Dispose()

		    if (constant32 != 0)
                goto INSN_182402385
            endif

		    if (local11 == 0)
                goto INSN_18240236F
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 144)
                goto INSN_18240236F
            endif
		    return local10

		    INSN_18240236F:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182402385:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalHelper
	static System.Int32 GetRequiredCompletedAmount(ProjectM.PrefabGUID requestedAchievement, System.Collections.Generic.List`1<ProjectM.AchievementEntryData> sortedAchievements)
		. = 18446744073709551614
		System.Int32 local2 = requestedAchievement.GuidHash
		System.Int32 120 = 120
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_182402041
            endif

		    if (local4 == 0)
                goto INSN_182402034
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 71)
                goto INSN_182402034
            endif
		    return local4

		    INSN_182402034:
		    throw new System.NullReferenceException()

		    INSN_182402041:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalHelper
	static StunLocalization.LocalizedString FetchRewardString(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.JournalSettings jSettings, ProjectM.PrefabGUID reward, StunLocalization.LocalizationKey overrideText)
		ulong local6 = 0
		ulong local7 = 0
		  = .

		System.Boolean boolean = .TryGetValue(gameDataSystem, local6) //(TKey key, TValue& value)

		if (boolean == False)
		    StunLocalization.LocalizationKey lKey_VBloodFlavor = jSettings.LKey_VBloodFlavor

		    System.Boolean boolean2 = .TryGetValue(gameDataSystem, local6) //(TKey key, TValue& item)

		    System.Boolean boolean3 = .HasComponent<ProjectM.ChangeAbilityOnGameplayEvent>()

		    if (boolean3 == False)

		        System.Boolean boolean4 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>()

		        if (boolean4 != False)

		            System.Boolean boolean5 = .HasComponent<ProjectM.ProgressionBookRecipeElement>()

		            if (boolean5 != False)

		                System.Boolean boolean6 = .HasComponent<ProjectM.ProgressionBookTechElement>()

		                if (boolean6 != False)

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> buffer = .GetBuffer<ProjectM.ProgressionBookTechElement>()

		                    ProjectM.UI.JournalHelper.FetchTechReward()

		                    System.Boolean isEmpty = .IsEmpty

		                    if (isEmpty == False)

		                        System.Int32 length = .Length

		                        if (length > 0)

		                            System.Boolean isEmpty2 = jSettings.IsEmpty

		                            if (isEmpty2 != False)

		                                System.Boolean isEmpty3 = jSettings.IsEmpty

		                                if (isEmpty3 != False)

		                                    System.Int32 length2 = jSettings.Length

		                                    if (length2 > 0)

		                                        ProjectM.ProgressionBookShapeshiftElement item = jSettings.Item
		                                        ProjectM.PrefabGUID local25 = item.Shapeshift

		                                        ProjectM.ManagedDataRegistry managedDataRegistry = prefabCollectionSystem.ManagedDataRegistry
		                                        System.Int32 local28 = local25.GuidHash

		                                        System.Boolean boolean7 = prefabCollectionSystem.TryGet<ProjectM.ManagedAbilityGroupData>()

		                                        if (boolean7 != False)
		                                              = boolean7.
		                                            System.Int64 local31 = 1

		                                            System.String string = StunLocalization.Localization.Get(lKey_VBloodFlavor, local31) //(LocalizationKey key, Boolean logIfNotExists)

		                                            System.String string2 = System.String.Concat("", string) //(String str0, String str1)

		                                            System.Int32 length3 = .Length

		                                            if (local7 >= length3)
                                                        goto INSN_182400AE4
                                                    endif

		                                            System.String string3 = System.String.Concat(string2, ", ") //(String str0, String str1)
		                                        else

		                                            System.String string4 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", boolean7) //(String format, Object arg0)

		                                            UnityEngine.Debug.LogWarning(string4) //(Object message)
		                                        endif
                                                
		                                        local7 += 1

		                                        System.Int32 length4 = string4.Length
		                                    endif
                                            
		                                    System.Int64 local42 = 1
		                                      = length2.
		                                    StunLocalization.LocalizedKeyValue[] local43 = new StunLocalization.LocalizedKeyValue[1]

		                                    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		                                endif
                                        
		                                System.Int64 local46 = 1
		                                  = isEmpty3.
		                                StunLocalization.LocalizedKeyValue[] local47 = new StunLocalization.LocalizedKeyValue[1]

		                                StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		                                local47[0] = constant116
		                                local47[0] = local51
		                                local47[0] = local52
		                                local47[0] = local53

		                                System.Boolean boolean8 = .Set()
		                            endif
                                    
		                            System.Int64 local57 = 1
		                              = isEmpty2.
		                            StunLocalization.LocalizedKeyValue[] local58 = new StunLocalization.LocalizedKeyValue[1]

		                            StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		                        endif
                                

		                        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> buffer2 = .GetBuffer<ProjectM.ProgressionBookBlueprintElement>()

		                        System.Int32 length5 = .Length

		                        System.Boolean isEmpty4 = .IsEmpty

		                        if (isEmpty4 != False)
                                    goto INSN_182400CDB
                                endif

		                        System.Int32 length6 = .Length

		                        INSN_182400CDB:

		                        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> buffer3 = .GetBuffer<ProjectM.ProgressionBookRecipeElement>()

		                        System.Int32 length7 = .Length

		                        System.Boolean isEmpty5 = .IsEmpty

		                        if (isEmpty5 != False)
                                    goto INSN_182400D3E
                                endif

		                        System.Int32 length8 = .Length

		                        INSN_182400D3E:

		                        System.Boolean isEmpty6 = local7.IsEmpty

		                        if (isEmpty6 != False)
                                    goto INSN_182401AAD
                                endif
		                        System.Int64 local72 = 1
		                          = isEmpty6.
		                        StunLocalization.LocalizedKeyValue[] local73 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()

		                        System.Boolean isEmpty7 = jSettings.IsEmpty

		                        if (isEmpty7 == False)
                                    goto INSN_18240124E
                                endif

		                        System.Boolean isEmpty8 = jSettings.IsEmpty

		                        if (isEmpty8 == False)
                                    goto INSN_1824011ED
                                endif

		                        System.Int32 length9 = jSettings.Length

		                        if (length9 <= 0)
                                    goto INSN_182400FBA
                                endif

		                        ProjectM.ProgressionBookRecipeElement item2 = jSettings.Item
		                        ProjectM.PrefabGUID local83 = item2.Recipe
		                          = prefabCollectionSystem.
		                        ProjectM.PrefabGUID local84 = item2.Recipe

		                        System.Boolean boolean9 = jSettings.TryGetValue()

		                        if (boolean9 == False)
                                    goto INSN_182400F49
                                endif

		                        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer4 = jSettings.GetBuffer<ProjectM.RecipeOutputBuffer>()

		                        System.Int32 length10 = jSettings.Length

		                        if (length10 == 0)
                                    goto INSN_182400F9E
                                endif

		                        ProjectM.ManagedDataRegistry managedDataRegistry2 = prefabCollectionSystem.ManagedDataRegistry
		                        ulong local90 = 0

		                        ProjectM.RecipeOutputBuffer item3 = prefabCollectionSystem.Item
		                        ProjectM.PrefabGUID local92 = item3.Guid

		                        System.Boolean boolean10 = prefabCollectionSystem.TryGet<ProjectM.ManagedItemData>()

		                        if (boolean10 == False)
                                    goto INSN_182400F9E
                                endif
		                          = boolean10.

		                        System.String string5 = StunLocalization.Localization.Get()

		                        System.String string6 = System.String.Concat("", string5) //(String str0, String str1)

		                        System.Int32 length11 = .Length

		                        if (local7 >= length11)
                                    goto INSN_182400F9E
                                endif

		                        System.String string7 = System.String.Concat(string6, ", ") //(String str0, String str1)

		                        INSN_182400F49:

		                        System.String string8 = System.String.Format("Couldn't find Recipe Prefab for guid {0}", string7) //(String format, Object arg0)

		                        UnityEngine.Debug.LogWarning(string8) //(Object message)

		                        INSN_182400F9E:
		                        local7 += 1

		                        System.Int32 length12 = string8.Length

		                        INSN_182400FBA:

		                        System.Boolean isEmpty9 = string8.IsEmpty

		                        if (isEmpty9 != False)
                                    goto INSN_182401197
                                endif

		                        System.Int32 length13 = string8.Length

		                        if (length13 <= 0)
                                    goto INSN_182401197
                                endif

		                        ProjectM.TechUnlockRecipeBuffer item4 = string8.Item
		                        ProjectM.PrefabGUID local110 = item4.Guid
		                          = prefabCollectionSystem.
		                        ProjectM.PrefabGUID local111 = item4.Guid

		                        System.Boolean boolean11 = string8.TryGetValue()

		                        if (boolean11 == False)
                                    goto INSN_182401127
                                endif

		                        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer5 = string8.GetBuffer<ProjectM.RecipeOutputBuffer>()

		                        System.Int32 length14 = string8.Length

		                        if (length14 == 0)
                                    goto INSN_18240117D
                                endif

		                        ProjectM.ManagedDataRegistry managedDataRegistry3 = prefabCollectionSystem.ManagedDataRegistry
		                        ulong local117 = 0

		                        ProjectM.RecipeOutputBuffer item5 = prefabCollectionSystem.Item
		                        ProjectM.PrefabGUID local119 = item5.Guid

		                        System.Boolean boolean12 = prefabCollectionSystem.TryGet<ProjectM.ManagedItemData>()

		                        if (boolean12 == False)
                                    goto INSN_18240117D
                                endif
		                          = boolean12.

		                        System.String string9 = StunLocalization.Localization.Get()

		                        System.String string10 = System.String.Concat(string7, string9) //(String str0, String str1)

		                        System.Int32 length15 = string7.Length

		                        if (local7 >= length15)
                                    goto INSN_18240117D
                                endif

		                        System.String string11 = System.String.Concat(string10, ", ") //(String str0, String str1)

		                        INSN_182401127:

		                        System.String string12 = System.String.Format("Couldn't find Recipe Prefab for guid {0}", string11) //(String format, Object arg0)

		                        UnityEngine.Debug.LogWarning(string12) //(Object message)

		                        INSN_18240117D:
		                        local7 += 1

		                        System.Int32 length16 = string12.Length

		                        INSN_182401197:
		                        System.Int64 local134 = 1
		                          = length16.
		                        StunLocalization.LocalizedKeyValue[] local135 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()

		                        INSN_1824011ED:
		                        System.Int64 local138 = 1
		                          = localizedKeyValue5.
		                        StunLocalization.LocalizedKeyValue[] local139 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()

		                        INSN_18240124E:
		                        System.Int64 local143 = 1
		                          = localizedKeyValue6.
		                        StunLocalization.LocalizedKeyValue[] local144 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create()

		                        System.Boolean isEmpty10 = string11.IsEmpty

		                        if (isEmpty10 == False)
                                    goto INSN_182401626
                                endif

		                        System.Boolean isEmpty11 = string11.IsEmpty

		                        if (isEmpty11 == False)
                                    goto INSN_1824015C5
                                endif

		                        System.Int32 length17 = string11.Length

		                        if (length17 <= 0)
                                    goto INSN_182401421
                                endif

		                        ProjectM.ProgressionBookBlueprintElement item6 = string11.Item
		                        ProjectM.PrefabGUID local154 = item6.Blueprint

		                        ProjectM.ManagedDataRegistry managedDataRegistry4 = prefabCollectionSystem.ManagedDataRegistry
		                        System.Int32 local157 = local154.GuidHash

		                        System.Boolean boolean13 = prefabCollectionSystem.TryGet<ProjectM.ManagedBlueprintData>()

		                        if (boolean13 == False)
                                    goto INSN_1824013B0
                                endif
		                          = boolean13.

		                        System.String string13 = StunLocalization.Localization.Get()

		                        System.String string14 = System.String.Concat("", string13) //(String str0, String str1)

		                        System.Int32 length18 = .Length

		                        if (local7 >= length18)
                                    goto INSN_182401405
                                endif

		                        System.String string15 = System.String.Concat(string14, ", ") //(String str0, String str1)

		                        INSN_1824013B0:

		                        System.String string16 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", string15) //(String format, Object arg0)

		                        UnityEngine.Debug.LogWarning(string16) //(Object message)

		                        INSN_182401405:
		                        local7 += 1

		                        System.Int32 length19 = string16.Length

		                        INSN_182401421:

		                        System.Boolean isEmpty12 = string16.IsEmpty

		                        if (isEmpty12 != False)
                                    goto INSN_18240156F
                                endif

		                        System.Int32 length20 = string16.Length

		                        if (length20 <= 0)
                                    goto INSN_18240156F
                                endif

		                        ProjectM.TechUnlockBlueprintBuffer item7 = string16.Item
		                        ProjectM.PrefabGUID local175 = item7.Guid

		                        ProjectM.ManagedDataRegistry managedDataRegistry5 = prefabCollectionSystem.ManagedDataRegistry
		                        System.Int32 local178 = local175.GuidHash

		                        System.Boolean boolean14 = prefabCollectionSystem.TryGet<ProjectM.ManagedBlueprintData>()

		                        if (boolean14 == False)
                                    goto INSN_1824014FF
                                endif
		                          = boolean14.

		                        System.String string17 = StunLocalization.Localization.Get()

		                        System.String string18 = System.String.Concat(string15, string17) //(String str0, String str1)

		                        System.Int32 length21 = string15.Length

		                        if (local7 >= length21)
                                    goto INSN_182401555
                                endif

		                        System.String string19 = System.String.Concat(string18, ", ") //(String str0, String str1)

		                        INSN_1824014FF:

		                        System.String string20 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", string19) //(String format, Object arg0)

		                        UnityEngine.Debug.LogWarning(string20) //(Object message)

		                        INSN_182401555:
		                        local7 += 1

		                        System.Int32 length22 = string20.Length

		                        INSN_18240156F:
		                        System.Int64 local193 = 1
		                          = length22.
		                        StunLocalization.LocalizedKeyValue[] local194 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue8 = StunLocalization.LocalizedKeyValue.Create()

		                        INSN_1824015C5:
		                        System.Int64 local197 = 1
		                          = localizedKeyValue8.
		                        StunLocalization.LocalizedKeyValue[] local198 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue9 = StunLocalization.LocalizedKeyValue.Create()

		                        INSN_182401626:
		                        System.Int64 local202 = 1
		                          = localizedKeyValue9.
		                        StunLocalization.LocalizedKeyValue[] local203 = new StunLocalization.LocalizedKeyValue[1]

		                        StunLocalization.LocalizedKeyValue localizedKeyValue10 = StunLocalization.LocalizedKeyValue.Create()
		                    endif
                            

		                    System.Boolean boolean15 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionGainXPLevelWisdom>()

		                    if (boolean15 == False)
                                goto INSN_182401AAD
                            endif

		                    if (boolean15 == False)
                                goto INSN_1824017DB
                            endif

		                    if (boolean15 == False)
                                goto INSN_182401784
                            endif

		                    if (boolean15 == False)
                                goto INSN_18240172A
                            endif

		                    if (boolean15 != True)
                                goto INSN_182401AAD
                            endif
		                    System.Int64 local208 = 1
		                      = boolean15.
		                    StunLocalization.LocalizedKeyValue[] local209 = new StunLocalization.LocalizedKeyValue[1]

		                    System.Boolean boolean16 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>()

		                    INSN_18240172A:
		                    System.Int64 local212 = 1
		                      = boolean16.
		                    StunLocalization.LocalizedKeyValue[] local213 = new StunLocalization.LocalizedKeyValue[1]

		                    System.Boolean boolean17 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>()

		                    INSN_182401784:
		                    System.Int64 local216 = 1
		                      = boolean17.
		                    StunLocalization.LocalizedKeyValue[] local217 = new StunLocalization.LocalizedKeyValue[1]

		                    System.Boolean boolean18 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>()

		                    INSN_1824017DB:
		                    System.Int64 local220 = 1
		                      = boolean18.
		                    StunLocalization.LocalizedKeyValue[] local221 = new StunLocalization.LocalizedKeyValue[1]

		                    System.Boolean boolean19 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>()
		                    local221[0] = constant302
		                      = boolean19.
		                    local221[0] = 
		                      = boolean19.
		                    local221[0] = constant302
		                      = boolean19.
		                    local221[0] = 

		                    System.Boolean boolean20 = .Set()
		                endif
                        

		                Unity.Entities.DynamicBuffer`1<ProjectM.ChangeAbilityOnGameplayEvent> buffer6 = .GetBuffer<ProjectM.ChangeAbilityOnGameplayEvent>()

		                T item8 = .Item
		                ulong local230 = 0

		                System.Boolean isEmpty13 = local7.IsEmpty

		                if (isEmpty13 == False)
                            goto INSN_1824019AA
                        endif

		                Unity.Entities.Entity item9 = local7.Item

		                System.Boolean boolean21 = local7.HasComponent<ProjectM.AbilityTooltipData>(item9) //(Entity entity)

		                if (boolean21 == False)
                            goto INSN_182401AAD
                        endif

		                ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(local7, item9) //(EntityManager manager, Entity entity)
		                  = local7.
		                System.Int64 local236 = 1
		                StunLocalization.LocalizedKeyValue[] local237 = new StunLocalization.LocalizedKeyValue[1]
		                StunLocalization.LocalizationKey name = componentData.Name

		                StunLocalization.LocalizedKeyValue localizedKeyValue11 = StunLocalization.LocalizedKeyValue.Create()

		                INSN_1824019AA:
		                System.Int64 local241 = 1
		                StunLocalization.FloatValue floatValue = localizedKeyValue11.FloatValue
		                StunLocalization.LocalizedKeyValue[] local243 = new StunLocalization.LocalizedKeyValue[1]

		                StunLocalization.LocalizedKeyValue localizedKeyValue12 = StunLocalization.LocalizedKeyValue.Create()
		                local243[0] = constant330
		                local243[0] = local248
		                local243[0] = local249
		                local243[0] = local250

		                System.Boolean boolean22 = .Set()
		                  = .

		                .Add()
		            endif
                    
		            entityManager.m_EntityDataAccess = local6
		            entityManager. = 
		            return entityManager
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalHelper
	static System.Int32 GetSubTaskProgress(System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> achievementSubTasksInProgress, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local2 = prefabGuid.GuidHash
		ulong local3 = 0
		System.Int32 32 = 32
		System.Int32 _size = achievementSubTasksInProgress._size

		if (local3 < _size)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = achievementSubTasksInProgress._items
		     local8 = _items[]

		    [instruction error - managed method being called is null]

		    if (_size == 0)
		        local3 += 1
		         += 8
		    endif
            
		    return local8
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalHelper
	static System.Void FetchTechReward(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> unlocksTechs, Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer>& techRecipe, Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer>& techBlueprint, Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement>& techShapeshifts, StunLocalization.LocalizationKey& rewardString)
		ulong local8 = 0
		ulong local10 = 0

		System.Int32 length = unlocksTechs.Length

		if (length > 0)

		    ProjectM.ProgressionBookTechElement item = unlocksTechs.Item
		    ProjectM.PrefabGUID local14 = item.Tech
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap
		    ProjectM.PrefabGUID local16 = item.Tech

		    Unity.Entities.Entity item2 = .Item

		    ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry
		    System.Int32 local20 = local14.GuidHash

		    System.Boolean boolean = .TryGet<ProjectM.ManagedTechData>()

		    if (boolean != False)

		        if ( != 0)
		              = local10.
		        endif
                

		        Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer> buffer = .GetBuffer<ProjectM.TechUnlockRecipeBuffer>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer> buffer2 = .GetBuffer<ProjectM.TechUnlockBlueprintBuffer>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement> buffer3 = .GetBuffer<ProjectM.ProgressionBookShapeshiftElement>()
		        local10 += 1

		        System.Int32 length2 = unlocksTechs.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalHelper
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,StunLocalization.LocalizedString> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,StunLocalization.LocalizedString>()

		dictionary..ctor()
		. = dictionary



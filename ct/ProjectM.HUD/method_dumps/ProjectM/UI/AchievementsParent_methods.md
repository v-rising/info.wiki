Type: AchievementsParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Collections.Generic.List`1<ProjectM.AchievementEntryData> get_AllEntriesData()
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> AllEntriesData = this.<AllEntriesData>k__BackingField
		return AllEntriesData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_AllEntriesData(System.Collections.Generic.List`1<ProjectM.AchievementEntryData> value)
		this.<AllEntriesData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> get_AllVBloods()
		System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> AllVBloods = this.<AllVBloods>k__BackingField
		return AllVBloods



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_AllVBloods(System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> value)
		this.<AllVBloods>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> get_AchievementSubTasksInProgress()
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> AchievementSubTasksInProgress = this.<AchievementSubTasksInProgress>k__BackingField
		return AchievementSubTasksInProgress



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_AchievementSubTasksInProgress(System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> value)
		this.<AchievementSubTasksInProgress>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> get_AchievementsClaimed()
		System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> AchievementsClaimed = this.<AchievementsClaimed>k__BackingField
		return AchievementsClaimed



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_AchievementsClaimed(System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> value)
		this.<AchievementsClaimed>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> get_AchievementsDiscovered()
		System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> AchievementsDiscovered = this.<AchievementsDiscovered>k__BackingField
		return AchievementsDiscovered



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_AchievementsDiscovered(System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> value)
		this.<AchievementsDiscovered>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	ProjectM.PrefabGUID get_ClosestVBloodSourceAchievement()
		ProjectM.PrefabGUID ClosestVBloodSourceAchievement = this.<ClosestVBloodSourceAchievement>k__BackingField
		return ClosestVBloodSourceAchievement



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_ClosestVBloodSourceAchievement(ProjectM.PrefabGUID value)
		this.<ClosestVBloodSourceAchievement>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	ProjectM.PrefabGUID get_TrackVBloodSource()
		ProjectM.PrefabGUID TrackVBloodSource = this.<TrackVBloodSource>k__BackingField
		return TrackVBloodSource



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void set_TrackVBloodSource(ProjectM.PrefabGUID value)
		this.<TrackVBloodSource>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean get_IsClaimButtonHovered()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.AchievementEntry> achievementEntries = this.AchievementEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local1.
		      = local1.

		    UnityEngine.Transform transform = .transform

		    UnityEngine.Vector3 localScale = .localScale

		    if (localScale != 0)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant24 != 0)
                goto INSN_18255260A
            endif

		    if (local3 == 0)
                goto INSN_1825525EA
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 59)
                goto INSN_1825525EA
            endif
		    return local2

		    INSN_1825525EA:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18255260A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean get_IsBackgroundHovered()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.AchievementEntry> achievementEntries = this.AchievementEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 0)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_182552406
            endif

		    if (local3 == 0)
                goto INSN_1825523E6
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 59)
                goto INSN_1825523E6
            endif
		    return local2

		    INSN_1825523E6:
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182552406:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		System.Int32 104 = 104
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> list = new System.Collections.Generic.List`1<ProjectM.AchievementEntryData>()

		list..ctor()
		this._SortedAchievements = list
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> list2 = new System.Collections.Generic.List`1<ProjectM.AchievementEntryData>()

		list2..ctor()
		this.<AllEntriesData>k__BackingField = list2
		System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting>()

		hashSet..ctor()
		this.<AllVBloods>k__BackingField = hashSet
		ProjectM.UI.AchievementsCollection allAchievementsCollection = this.AllAchievementsCollection
		System.Collections.Generic.List`1<ProjectM.AchievementAuthoring> entries = allAchievementsCollection.Entries
		ulong local7 = 0
		System.Int32 32 = 32
		System.Int32 _size = entries._size

		if (local7 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = entries._items
		     local11 = _items[]
		    local11. = local7

		    ProjectM.PrefabGuidComponent component = local11.GetComponent<ProjectM.PrefabGuidComponent>()
		    local11. = component
		    System.Int32 104 = 104

		    .SetFromAuthoring()

		    .Add()
		    local7 += 1
		     += 8
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void ClaimButtonEnter()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void ClaimButtonExit()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void Update()
		ulong local2 = 0

		this.UpdateAchievementOrderBasedOnCompleted()

		System.Boolean isBackgroundHovered = this.IsBackgroundHovered
		StunShared.UI.Motion2DInOut backgroundMotion2DInOut = this.BackgroundMotion2DInOut

		StunShared.UI.Evaluateable/State state = backgroundMotion2DInOut.Evaluate(isBackgroundHovered) //(Boolean show)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		  = _UIDataSystem.
		  = _UIDataSystem.
		  = _UIDataSystem.
		  = _UIDataSystem.
		  = _UIDataSystem.
		ulong local19 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local19, isBackgroundHovered) //(Int32 culture, Boolean bUseUserOverride)

		[instruction error - managed method being called is null]

		if (cultureData != 0)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		    if (boolean != False)

		        System.Boolean boolean2 = _EntityManager.TryGetSyncedEntity()

		        if (boolean2 != False)
		            Unity.Entities.EntityManager _EntityManager2 = this._EntityManager

		            System.Int32 unlockedAbilityCount = ProjectM.ProgressionUtility.GetUnlockedAbilityCount()
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.UI.AchievementEntry> achievementEntries = this.AchievementEntries
		        ulong local30 = 0
		        System.Int64 local32 = 32

		        while (local2 < )
		            ulong local33 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = achievementEntries._items
		             local35 = _items[local32]

		            UnityEngine.Transform transform = local35.transform

		            System.Int32 siblingIndex = transform.GetSiblingIndex()
		              = .
		            System.Boolean local41 = siblingIndex == 0

		            StunShared.UI.UIHelper.SetActive<LocalizedText>()
		              = .

		            StunShared.UI.UIHelper.SetActive<LocalizedText>()
		              = .

		            StunShared.UI.UIHelper.SetActive()
		              = .
		            ulong local43 = 0

		            System.Globalization.CultureData cultureData2 = System.Globalization.CultureData.GetCultureData(local43, local41) //(Int32 culture, Boolean bUseUserOverride)

		            [instruction error - managed method being called is null]

		            if (cultureData2 == 0)

		                if (siblingIndex != 0)
		                endif
                        

		                System.Boolean boolean3 = this.TryFillEntry()
		                System.Int64 local48 = 1
		            endif
                    
		              = .
		            ulong local49 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (cultureData2 == 0)
                        goto INSN_182551FEC
                    endif
		              = .

		            if (local41 != False)
                        goto INSN_182551861
                    endif
		              = .

		            INSN_182551861:

		            if (local41 == False)
                        goto INSN_18255195B
                    endif
		            ProjectM.UI.JournalSettings settings = this.Settings
		              = .
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		              = .

		            StunLocalization.LocalizedString localizedString = ProjectM.UI.JournalHelper.FetchRewardString()

		            local41.Set()
		              = .
		              = .

		            local41.Set()

		            INSN_18255195B:

		            if ("{il2cpp array field local35->}" == 0)
                        goto INSN_182551CCA
                    endif
		            ProjectM.UI.JournalSettings settings2 = this.Settings
		            StunLocalization.LocalizationKey lKey_HuntVBlood = settings2.LKey_HuntVBlood

		            System.Boolean boolean4 = local41.Equals()

		            if (boolean4 != False)
                        goto INSN_182551B60
                    endif
		            ProjectM.UI.JournalSettings settings3 = this.Settings
		            StunLocalization.LocalizationKey lKey_TrackVBlood = settings3.LKey_TrackVBlood

		            System.Boolean boolean5 = local41.Equals()

		            if (boolean5 != False)
                        goto INSN_1825519FF
                    endif
		              = .
		              = .

		            local41.Set(lKey_TrackVBlood) //(LocalizationKey localizationKey)

		            INSN_1825519FF:
		              = .

		            System.Boolean boolean6 = local41.TryGetValue()

		            System.Boolean boolean7 = .HasComponent<ProjectM.CharacterHUD>()

		            if (boolean7 == False)
                        goto INSN_182551CCA
                    endif

		            ProjectM.CharacterHUD componentData = .GetComponentData<ProjectM.CharacterHUD>()
		            System.Byte byte0058 = componentData.Name.bytes.byte0058
		            ProjectM.UI.JournalSettings settings4 = this.Settings
		            System.Int64 local79 = 1
		            StunLocalization.LocalizationKey lKey_TrackVBlood2 = settings4.LKey_TrackVBlood
		            StunLocalization.LocalizedKeyValue[] local81 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            local81[0] = constant72
		            local81[0] = local85
		            local81[0] = local86
		            local81[0] = local87

		            System.Boolean boolean8 = .Set(lKey_TrackVBlood2, local81) //(LocalizationKey key, LocalizedKeyValue[] values)
		              = .

		            INSN_182551B60:
		              = .

		            System.Boolean boolean9 = .TryGetValue()

		            System.Boolean boolean10 = .HasComponent<ProjectM.CharacterHUD>()

		            if (boolean10 == False)
                        goto INSN_182551CCA
                    endif

		            ProjectM.CharacterHUD componentData2 = .GetComponentData<ProjectM.CharacterHUD>()
		            System.Byte byte00582 = componentData2.Name.bytes.byte0058
		            ProjectM.UI.JournalSettings settings5 = this.Settings
		            System.Int64 local97 = 1
		            StunLocalization.LocalizationKey lKey_HuntVBlood2 = settings5.LKey_HuntVBlood
		            StunLocalization.LocalizedKeyValue[] local99 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		            local99[0] = constant88
		            local99[0] = local103
		            System.String format = localizedKeyValue2.FloatValue.Format
		            local99[0] = format
		            local99[0] = local105

		            System.Boolean boolean11 = .Set(lKey_HuntVBlood2, local99) //(LocalizationKey key, LocalizedKeyValue[] values)
		              = .

		            .Set()

		            INSN_182551CCA:
		              = .
		            ulong local109 = 0
		              = .

		            if (constant89 == 0)
                        goto INSN_182551EA6
                    endif
		            ulong local111 = 0
		            System.Int64 local112 = local111 * 28
		            local109 += 1

		            UnityEngine.RectTransform rect = local111.Rect
		            System.Int64 local116 = 1

		            StunShared.UI.UIHelper.SetActive(rect, local116) //(RectTransform transform, Boolean isActive)
		            System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> AchievementSubTasksInProgress = this.<AchievementSubTasksInProgress>k__BackingField

		            System.Int32 subTaskProgress = ProjectM.UI.JournalHelper.GetSubTaskProgress()
		            System.Boolean local120 = subTaskProgress <= siblingIndex
		              = AchievementSubTasksInProgress.
		              = AchievementSubTasksInProgress.

		            if (local120 == False)

		                if (subTaskProgress > 0)
		                      = AchievementSubTasksInProgress.
		                else
		                      = AchievementSubTasksInProgress.
		                endif
                        
		                  = local111.

		                [instruction error - managed method being called is null]
		                  = local111.

		                AchievementSubTasksInProgress.Set()
		                local111 += 1
		            endwhile
                    
		            goto INSN_182551EA1
                    
		              = .
		            local111. = format

		            System.Int32 int32 = System.Math.Min()

		            local111.SetQuestText()
		            local111 += 1

		            INSN_182551EA1:

		            INSN_182551EA6:

		            if (local109 < _GameDataSystem._RegisterManagedDataQuery)

		                UnityEngine.RectTransform rect2 = local110.Rect
		                ulong local129 = 0

		                [instruction error - managed method being called is null]
		                local109 += 1
		            endwhile
                    
		            goto INSN_1825520E2
                    
		              = .
		            local35. = 0

		            System.Boolean isPrioritizationOrder = AchievementSubTasksInProgress.IsPrioritizationOrder(local129, siblingIndex) //(PrefabGUID achievementGUID, Int32 index)

		            if (isPrioritizationOrder == False)
                        goto INSN_182552036
                    endif
		              = .

		            System.Boolean isAchievementCompletedV2 = AchievementSubTasksInProgress.IsAchievementCompletedV2(local129) //(PrefabGUID achievementGuid)

		            if (isAchievementCompletedV2 == False)
                        goto INSN_182552003
                    endif
		              = .

		            System.Boolean isAchievementClaimedV2 = AchievementSubTasksInProgress.IsAchievementClaimedV2(local129) //(PrefabGUID achievementGuid)
		              = .

		            if (isAchievementClaimedV2 == False)
                        goto INSN_182551FAE
                    endif
		            ulong local137 = 0

		            StunShared.UI.Evaluateable/State state2 = AchievementSubTasksInProgress.Evaluate(local137) //(Boolean show)
		              = .
		            System.Int32 local139 = state2.value__
		            ulong local141 = 0

		            StunShared.UI.Evaluateable/State state3 = AchievementSubTasksInProgress.Evaluate(local141) //(Boolean show)

		            if (local139 == 2)

		                if (state3 == local139)
		                    ulong local143 = 0

		                    System.Int64 workingSet = System.Environment.WorkingSet
		                    local35. = workingSet

		                    System.Boolean boolean12 = AchievementSubTasksInProgress.TryFillEntry()

		                    if (boolean12 == False)
                                goto INSN_182551FEC
                            endif
		                    System.Int64 local147 = 1

		                    INSN_182551FAE:
		                    System.Int64 local149 = 1

		                    StunShared.UI.Evaluateable/State state4 = AchievementSubTasksInProgress.Evaluate(local149) //(Boolean show)
		                      = .
		                    System.Int32 local151 = state4.value__
		                    System.Int64 local153 = 1

		                    StunShared.UI.Evaluateable/State state5 = AchievementSubTasksInProgress.Evaluate(local153) //(Boolean show)
		                endif
                        

		                if (local139 == 1)
                            goto INSN_182551FF2
                        endif
		            endif
                    

		            if (state3 == 1)
                        goto INSN_182551FF2
                    endif

		            INSN_182551FEC:

		            INSN_182551FF2:

		            INSN_182552003:
		              = .
		            System.Int64 local157 = 1

		            StunShared.UI.Evaluateable/State state6 = AchievementSubTasksInProgress.Evaluate(local157) //(Boolean show)
		              = .
		            System.Int32 local159 = state6.value__

		            INSN_182552036:
		              = .
		        endwhile
                
		        goto INSN_1825520E2
                
		        local32 += 8
		          = AchievementSubTasksInProgress.
		        local2 += 1
		    endwhile
            

		    if (AchievementSubTasksInProgress == 0)
                goto INSN_1825520A6
            endif
		      = AchievementSubTasksInProgress.

		    UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate()

		    INSN_1825520A6:
		    return

		    INSN_1825520E2:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean TryFillEntry(ProjectM.UI.AchievementEntry achievementEntry, System.Int32 index, System.Int32 progressionUnlocked)

		if (index != 0)

		    if (index == 1)

		        if ( != 0)
		            ProjectM.PrefabGUID prefabGUID = achievementEntry.PrefabGUID

		            T value = .Value
		            System.Int32 local7 = prefabGUID.GuidHash

		            [instruction error - managed method being called is null]

		            UnityEngine.GameObject gameObject = achievementEntry.gameObject
		            System.Int64 local12 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject, local12) //(GameObject gameObject, Boolean isActive)

		            T value2 = gameObject.Value
		            achievementEntry.PrefabGUID = local14

		            T value3 = gameObject.Value
		            achievementEntry.Achievement = constant21
		              = .
		            achievementEntry.Achievement.TooltipSprite = 
		              = .
		            achievementEntry. = constant21
		              = .
		            achievementEntry. = 
		              = .
		            achievementEntry. = constant21
		              = .
		            achievementEntry. = 
		            StunShared.UI.Motion2DInOut motion2DInOut = achievementEntry.Motion2DInOut
		            System.Int64 local19 = 1

		            StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(local19) //(Boolean show)
		            achievementEntry.<Refresh>k__BackingField = True
		            System.Boolean local21 = value == 0
		            return local21
		        endif
                

		        if (index == 2)

		            if ( == 0)

		                if ( <= 3)

		                    UnityEngine.GameObject gameObject2 = achievementEntry.gameObject
		                    System.Int64 local25 = 1

		                    StunShared.UI.UIHelper.SetActive(gameObject2, local25) //(GameObject gameObject, Boolean isActive)
		                else
		                    System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements = this._SortedAchievements
		                    ulong local27 = 0

		                    while (local27 < )
		                        ulong local28 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                        T[] _items = _SortedAchievements._items
		                        T t = _items[local27]
		                        T t2 = _items[local27]

		                        System.Boolean isAchievementClaimedV2 = this.IsAchievementClaimedV2()

		                        if (isAchievementClaimedV2 == False)

		                            if (local27 != 0)
		                                local27 += 1
		                            endif
                                    
		                            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements2 = this._SortedAchievements
		                            local27 += 1
		                            local27 += 104
		                        endwhile
                                
		                        goto INSN_1825509A3
                                

		                        UnityEngine.GameObject gameObject3 = achievementEntry.gameObject
		                        System.Int64 local38 = 1

		                        StunShared.UI.UIHelper.SetActive(gameObject3, local38) //(GameObject gameObject, Boolean isActive)
		                        achievementEntry.PrefabGUID = gameObject3
		                        achievementEntry.Achievement = t2
		                        achievementEntry.Achievement.TooltipSprite = 
		                        achievementEntry. = t2
		                        achievementEntry. = 
		                        achievementEntry. = t2
		                        achievementEntry. = 
		                    endif
                            
		                    StunShared.UI.Motion2DInOut motion2DInOut2 = achievementEntry.Motion2DInOut
		                    System.Int64 local42 = 1

		                    StunShared.UI.Evaluateable/State state2 = motion2DInOut2.Evaluate(local42) //(Boolean show)
		                    achievementEntry.<Refresh>k__BackingField = True
		                endif
                        

		                UnityEngine.GameObject gameObject4 = achievementEntry.gameObject
		                ulong local48 = 0

		                StunShared.UI.UIHelper.SetActive(gameObject4, local48) //(GameObject gameObject, Boolean isActive)
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean IsPrioritizationOrder(ProjectM.PrefabGUID achievementGUID, System.Int32 index)
		System.Int32 local3 = achievementGUID.GuidHash

		if (index != 0)

		    if (index == 1)

		        if ( != 0)
		            return index
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements = this._SortedAchievements
		        ulong local5 = 0

		        while (local5 < )
		            ulong local6 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = _SortedAchievements._items
		            T t = _items[local5]

		            System.Boolean isAchievementClaimedV2 = this.IsAchievementClaimedV2()

		            if (isAchievementClaimedV2 == False)

		                if (local5 != 0)
		                    local5 += 1
		                endif
                        
		                System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements2 = this._SortedAchievements
		                local5 += 1
		                local5 += 104
		            endwhile
                    
		            goto INSN_182550275
                    

		            [instruction error - managed method being called is null]
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void UpdateAchievementOrderBasedOnCompleted()
		System.Int32 80 = 80
		System.Int32 104 = 104
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements = this._SortedAchievements

		_SortedAchievements.Clear()
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> AchievementSubTasksInProgress = this.<AchievementSubTasksInProgress>k__BackingField
		System.Int32 _size = AchievementSubTasksInProgress._size

		if (local5 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = AchievementSubTasksInProgress._items
		    T t = _items[local5]

		    System.Boolean isAchievementClaimedV2 = this.IsAchievementClaimedV2()

		    if (isAchievementClaimedV2 == False)
		        System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> AllVBloods = this.<AllVBloods>k__BackingField

		        System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()
		        T _current = enumerator._current
		          = enumerator.
		          = enumerator.
		          = enumerator.

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)

		            [instruction error - managed method being called is null]

		            if (boolean != False)
		                System.Int32 100 = 100

		                System.Boolean isEmpty = .IsEmpty

		                if (isEmpty == False)
                            goto INSN_182550C87
                        endif
		                ProjectM.UI.JournalSettings settings = this.Settings

		                INSN_182550C87:
		                ProjectM.UI.JournalSettings settings2 = this.Settings
		                StunLocalization.LocalizationKey lKey_HuntVBlood = settings2.LKey_HuntVBlood
		                ulong local31 = 0

		                [instruction error - managed method being called is null]
		                System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements2 = this._SortedAchievements

		                _SortedAchievements2.Add()
		                local5 += 1
		            else
		                local5 += 1
		            endif
                    

		            .Dispose()

		            if (constant48 != 0)
                        goto INSN_1825513F3
                    endif

		            if (local5 == 0)
                        goto INSN_182550DD3
                    endif
		            System.Int32 -1 = 4294967295
		        endif
                
		        local5 += 1
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.AchievementEntryData> AllEntriesData = this.<AllEntriesData>k__BackingField

		    while (local5 < )
		        ulong local43 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<ProjectM.AchievementEntryData> AllEntriesData2 = this.<AllEntriesData>k__BackingField
		        T[] _items2 = AllEntriesData._items
		        T t2 = _items2[local5]
		        ulong local47 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = AllEntriesData2._items
		        T t3 = _items3[local5]
		        ulong local50 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (_items3 == 0)
		            System.Int64 local52 = 32
		            System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> AchievementsClaimed = this.<AchievementsClaimed>k__BackingField
		            System.Int32 _size2 = AchievementsClaimed._size

		            if (local5 >= _size2)
                        goto INSN_18255121E
                    endif
		            ulong local55 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items4 = AchievementsClaimed._items
		             local58 = _items4[local52]

		            [instruction error - managed method being called is null]

		            if (_items4 == 0)
		                local5 += 1
		                local52 += 4
		            endif
                    

		            System.Boolean isAchievementCompletedV2 = this.IsAchievementCompletedV2()
		            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements3 = this._SortedAchievements

		            if (local5 >= )
                        goto INSN_182551182
                    endif
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.
		              = isAchievementCompletedV2.

		            System.Boolean isAchievementCompletedV22 = this.IsAchievementCompletedV2()

		            if (isAchievementCompletedV2 != isAchievementCompletedV22)
                        goto INSN_1825510DB
                    endif

		            INSN_1825510DB:

		            if (isAchievementCompletedV22 == False)
                        goto INSN_1825510EB
                    endif

		            if (isAchievementCompletedV2 != False)
                        goto INSN_1825510EB
                    endif
		            local5 += 1

		            INSN_1825510EB:
		            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements4 = this._SortedAchievements

		            _SortedAchievements4.Insert()

		            INSN_182551182:
		            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> AllEntriesData3 = this.<AllEntriesData>k__BackingField
		              = isAchievementCompletedV22.
		              = isAchievementCompletedV22.
		              = isAchievementCompletedV22.
		              = isAchievementCompletedV22.
		              = isAchievementCompletedV22.

		            _SortedAchievements3.Add()

		            INSN_18255121E:
		            local5 += 1
		            local5 += 104
		            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> AllEntriesData4 = this.<AllEntriesData>k__BackingField
		        endwhile
                
		        System.Int32 112 = 112
		        ProjectM.PrefabGUID TrackVBloodSource = this.<TrackVBloodSource>k__BackingField

		        [instruction error - managed method being called is null]

		        if (AllEntriesData4 == 0)
                    goto INSN_1825513C9
                endif
		        System.Int32 104 = 104
		        ProjectM.PrefabGUID TrackVBloodSource2 = this.<TrackVBloodSource>k__BackingField
		        ProjectM.UI.JournalSettings settings3 = this.Settings
		        StunLocalization.LocalizationKey lKey_TrackVBloodFlavor = settings3.LKey_TrackVBloodFlavor
		        StunLocalization.LocalizationKey lKey_TrackVBlood = settings3.LKey_TrackVBlood
		        ulong local87 = 0

		        [instruction error - managed method being called is null]
		        System.Int32 112 = 112

		        ..ctor()
		        this.TrackVBloodEntry = t2
		        this.TrackVBloodEntry = 0
		        this.TrackVBloodEntry = 0
		        this.TrackVBloodEntry = 0
		        this.TrackVBloodEntry = 0
		        this.TrackVBloodEntry = t2
		        this.TrackVBloodEntry = 0

		        INSN_1825513C9:
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1825513F3:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean IsDependencyClear(ProjectM.PrefabGUID dependency)
		System.Int32 local2 = dependency.GuidHash
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
		    System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> AchievementsClaimed = this.<AchievementsClaimed>k__BackingField
		    ulong local6 = 0
		    System.Int32 32 = 32

		    while (local6 < )
		        ulong local7 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = AchievementsClaimed._items
		         local10 = _items[]

		        [instruction error - managed method being called is null]

		        if (_items != 0)
                    goto INSN_18255011D
                endif
		        System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> AchievementsClaimed2 = this.<AchievementsClaimed>k__BackingField
		        local6 += 1
		         += 4
		    endwhile
            
		else
		    System.Int64 local13 = 1
		endif
        
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean IsAchievementCompletedV2(ProjectM.PrefabGUID achievementGuid)
		System.Int32 local2 = achievementGuid.GuidHash
		ulong local4 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.AchievementSubTaskEntry>()

		    if (boolean2 != False)
                goto INSN_18254FDE2
            endif

		    System.Boolean boolean3 = .HasComponent<ProjectM.VBloodConsumeSource>()

		    if (boolean3 != False)
		        System.Int32 1 = 1

		        System.Boolean isSubTaskCompleted = this.IsSubTaskCompleted()

		        if (isSubTaskCompleted != False)
                    goto INSN_18254FEAA
                endif
		    endif
            
		    ulong local12 = 0
		    return local12

		    INSN_18254FDE2:

		    Unity.Entities.DynamicBuffer`1<ProjectM.AchievementSubTaskEntry> buffer = .GetBuffer<ProjectM.AchievementSubTaskEntry>()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18254FEAA
            endif

		    ProjectM.AchievementSubTaskEntry item = .Item
		    ProjectM.PrefabGUID local16 = item.PrefabGuid
		    ProjectM.PrefabGUID local17 = item.PrefabGuid

		    System.Boolean boolean4 = .TryGetValue()

		    if (boolean4 != False)

		        ProjectM.AchievementSubTaskEntry componentData = .GetComponentData<ProjectM.AchievementSubTaskData>()
		        System.Int32 local21 = local17.GuidHash

		        System.Boolean isSubTaskCompleted2 = this.IsSubTaskCompleted()

		        if (isSubTaskCompleted2 != False)
		            local4 += 1

		            System.Int32 length2 = this.Length

		            INSN_18254FEAA:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean IsSubTaskCompleted(ProjectM.PrefabGUID prefabGuid, System.Int32 requiredCompletedCount)
		System.Int32 local3 = prefabGuid.GuidHash
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> AchievementSubTasksInProgress = this.<AchievementSubTasksInProgress>k__BackingField
		ulong local5 = 0
		System.Int32 32 = 32

		while (local5 < )
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = AchievementSubTasksInProgress._items
		     local10 = _items[]

		    [instruction error - managed method being called is null]

		    if (AchievementSubTasksInProgress != 0)
		        System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> AchievementSubTasksInProgress2 = this.<AchievementSubTasksInProgress>k__BackingField
		        local5 += 1
		         += 8
		    endwhile
            
		    goto INSN_182550353
            
		    System.Int64 local12 = 1

		    INSN_182550353:
		    return local12
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean IsAchievementClaimedV2(ProjectM.PrefabGUID achievementGuid)
		System.Int32 local3 = achievementGuid.GuidHash
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> AchievementsClaimed = this.<AchievementsClaimed>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_18254FC89
            endif

		    if (local6 == 0)
                goto INSN_18254FC70
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 65)
                goto INSN_18254FC70
            endif
		    return local5

		    INSN_18254FC70:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()

		    INSN_18254FC89:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void Initialize(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.UIDataSystem uIDataSystem)
		this._EntityManager = 0
		this._PrefabCollectionSystem = prefabCollectionSystem

		Unity.Entities.World world = .World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		this._UIDataSystem = uIDataSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Boolean IsAchievementDiscovered(ProjectM.PrefabGUID source)
		System.Int32 local3 = source.GuidHash
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> AchievementsDiscovered = this.<AchievementsDiscovered>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_182550049
            endif

		    if (local6 == 0)
                goto INSN_182550030
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 65)
                goto INSN_182550030
            endif
		    return local5

		    INSN_182550030:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()

		    INSN_182550049:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsParent
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> list = new System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>()

		list..ctor()
		this.<AchievementSubTasksInProgress>k__BackingField = list
		System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> list2 = new System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement>()

		list2..ctor()
		this.<AchievementsClaimed>k__BackingField = list2
		System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> list3 = new System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement>()

		list3..ctor()
		this.<AchievementsDiscovered>k__BackingField = list3

		base..ctor()
		return



Type: AnnouncementHUDParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		StunShared.UI.Motion2DBinding announcementAchievement = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject = announcementAchievement.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void Initialize(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.Entity entity)
		this._EntityManager = entityManager

		.AddComponentObject(entity, this) //(Entity entity, Object componentData)
		this._PrefabCollectionSystem = prefabCollectionSystem

		Unity.Entities.World world = .World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void ShowLevelUpAnnouncement(System.Int32 points)
		StunShared.UI.Motion2DBinding announcementAchievement = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject = announcementAchievement.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		StunShared.UI.Motion2DBinding announcementAchievement2 = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject2 = announcementAchievement2.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		LocalizedText achievement_Header = this.Achievement_Header
		StunLocalization.LocalizationKey lKey_LevelUpHeader = this.LKey_LevelUpHeader

		achievement_Header.Set(lKey_LevelUpHeader) //(LocalizationKey localizationKey)
		LocalizedText achievement_SubHeader = this.Achievement_SubHeader
		StunLocalization.LocalizationKey lKey_LevelUpText = this.LKey_LevelUpText
		StunLocalization.LocalizedKeyValue[] local16 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local16[0] = constant16
		local16[0] = local20
		local16[0] = local21
		local16[0] = local22

		achievement_SubHeader.Set(lKey_LevelUpText, local16) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void ShowBasicAnnouncement(StunLocalization.LocalizationKey headerKey, StunLocalization.LocalizationKey subHeaderKey)
		StunShared.UI.Motion2DBinding announcementAchievement = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject = announcementAchievement.gameObject
		ulong local7 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local7) //(GameObject gameObject, Boolean isActive)
		StunShared.UI.Motion2DBinding announcementAchievement2 = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject2 = announcementAchievement2.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		LocalizedText achievement_Header = this.Achievement_Header

		achievement_Header.Set()
		LocalizedText achievement_SubHeader = this.Achievement_SubHeader

		achievement_SubHeader.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void ShowAreaDiscovered(StunLocalization.LocalizationKey areaNameKey)
		StunShared.UI.Motion2DBinding announcementAchievement = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject = announcementAchievement.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		StunShared.UI.Motion2DBinding announcementAchievement2 = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject2 = announcementAchievement2.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		LocalizedText achievement_Header = this.Achievement_Header
		StunLocalization.LocalizationKey lKey_AreaDiscovered = this.LKey_AreaDiscovered

		achievement_Header.Set(lKey_AreaDiscovered) //(LocalizationKey localizationKey)
		LocalizedText achievement_SubHeader = this.Achievement_SubHeader

		achievement_SubHeader.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void FetchTechRewards(Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> unlocksTechs, Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer>& techRecipe, Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer>& techBlueprint, Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement>& techShapeshifts, StunLocalization.LocalizationKey& rewardString)
		ulong local6 = 0
		techRecipe.m_Buffer = local6
		techRecipe. = local6
		ulong local8 = 0
		techBlueprint.m_Buffer = local6
		techBlueprint. = local6

		System.Int32 length = unlocksTechs.Length

		if (length > 0)

		    ProjectM.ProgressionBookTechElement item = unlocksTechs.Item
		    ProjectM.PrefabGUID local12 = item.Tech
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    System.Int32 local15 = local12.GuidHash

		    Unity.Entities.Entity item2 = .Item
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry
		    System.Int32 local20 = local12.GuidHash

		    System.Boolean boolean = .TryGet<ProjectM.ManagedTechData>()

		    if (boolean != False)

		        if ( != 0)
		              = local8.
		        endif
                

		        Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer> buffer = .GetBuffer<ProjectM.TechUnlockRecipeBuffer>()
		        techRecipe.m_Buffer = constant30

		        Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer> buffer2 = .GetBuffer<ProjectM.TechUnlockBlueprintBuffer>()
		        techBlueprint.m_Buffer = constant34

		        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement> buffer3 = .GetBuffer<ProjectM.ProgressionBookShapeshiftElement>()
		        local8 += 1

		        System.Int32 length2 = unlocksTechs.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void ShowAchievementAnnouncement(ProjectM.PrefabGUID prefabGUID)
		System.Int32 local2 = prefabGUID.GuidHash
		ulong local3 = 0
		ulong local4 = 0
		StunShared.UI.Motion2DBinding announcementAchievement = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject = announcementAchievement.gameObject
		ulong local11 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local11) //(GameObject gameObject, Boolean isActive)
		StunShared.UI.Motion2DBinding announcementAchievement2 = this.AnnouncementAchievement

		UnityEngine.GameObject gameObject2 = announcementAchievement2.gameObject
		System.Int64 local16 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local16) //(GameObject gameObject, Boolean isActive)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = .HasComponent<ProjectM.AchievementData>(item) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>(item) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent<ProjectM.ProgressionBookRecipeElement>(item) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> buffer = .GetBuffer<ProjectM.ProgressionBookBlueprintElement>()

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> buffer2 = .GetBuffer<ProjectM.ProgressionBookRecipeElement>()

		            System.Int32 length = .Length

		            System.Int32 length2 = .Length
		            LocalizedText achievement_Header = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementPerk = this.LKey_AchievementPerk

		            achievement_Header.Set(lKey_AchievementPerk) //(LocalizationKey localizationKey)
		            LocalizedText achievement_SubHeader = this.Achievement_SubHeader

		            achievement_SubHeader.ForceSet("") //(String text)
		            StunLocalization.LocalizationKey lKey_AchievementRecipe = this.LKey_AchievementRecipe

		            achievement_SubHeader.Set(lKey_AchievementRecipe) //(LocalizationKey localizationKey)

		            System.Int32 length3 = achievement_SubHeader.Length

		            if (length3 > 0)

		                ProjectM.ProgressionBookRecipeElement item2 = achievement_SubHeader.Item
		                ProjectM.PrefabGUID local36 = item2.Recipe
		                ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                System.Int32 local39 = local36.GuidHash

		                System.Boolean boolean4 = achievement_SubHeader.TryGetValue()

		                if (boolean4 != False)

		                    System.Boolean boolean5 = .HasComponent<ProjectM.RecipeOutputBuffer>()

		                    if (boolean5 != False)

		                        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer3 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		                        System.Int32 length4 = .Length

		                        if (length4 <= 0)
                                    goto INSN_182560157
                                endif
		                        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		                        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry

		                        ProjectM.RecipeOutputBuffer item3 = _GameDataSystem2.Item
		                        ProjectM.PrefabGUID local48 = item3.Guid

		                        System.Boolean boolean6 = _GameDataSystem2.TryGet<ProjectM.ManagedItemData>()

		                        if (boolean6 != False)
		                              = boolean6.

		                            System.String string = StunLocalization.Localization.Get()

		                            System.String string2 = System.String.Concat("", string) //(String str0, String str1)

		                            System.Int32 length5 = .Length

		                            if (local4 < length5)

		                                System.String string3 = System.String.Concat(string2, ", ") //(String str0, String str1)
		                            endif
                                    
		                            local4 += 1

		                            System.Int32 length6 = _GameDataSystem2.Length
		                        else

		                            System.String string4 = System.String.Format("Couldn't find Recipe Prefab for guid {0}", boolean4) //(String format, Object arg0)

		                            UnityEngine.Debug.LogWarning(string4) //(Object message)
		                        endif
                                
		                        local4 += 1

		                        System.Int32 length7 = string4.Length
		                    endif
                            
		                    LocalizedText achievement_SubHeader2 = this.Achievement_SubHeader
		                    LocalizedText achievement_Header2 = this.Achievement_Header
		                    StunLocalization.LocalizationKey lKey_AchievementBlueprint = this.LKey_AchievementBlueprint

		                    achievement_Header2.Set(lKey_AchievementBlueprint) //(LocalizationKey localizationKey)

		                    System.Int32 length8 = achievement_Header2.Length

		                    if (length8 <= 0)
                                goto INSN_182560D4C
                            endif

		                    ProjectM.ProgressionBookBlueprintElement item4 = achievement_Header2.Item
		                    ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem
		                    ProjectM.PrefabGUID local71 = item4.Blueprint

		                    ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem3.ManagedDataRegistry
		                    System.Int32 local74 = local71.GuidHash

		                    System.Boolean boolean7 = _GameDataSystem3.TryGet<ProjectM.ManagedBlueprintData>()

		                    if (boolean7 == False)
                                goto INSN_182560284
                            endif
		                      = boolean7.
		                    System.Int64 local77 = 1

		                    System.String string5 = StunLocalization.Localization.Get(lKey_AchievementBlueprint, local77) //(LocalizationKey key, Boolean logIfNotExists)

		                    System.String string6 = System.String.Concat("", string5) //(String str0, String str1)

		                    System.Int32 length9 = .Length

		                    if (local4 >= length9)
                                goto INSN_1825602DA
                            endif

		                    System.String string7 = System.String.Concat(string6, ", ") //(String str0, String str1)

		                    INSN_182560284:

		                    System.String string8 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", string7) //(String format, Object arg0)

		                    UnityEngine.Debug.LogWarning(string8) //(Object message)

		                    INSN_1825602DA:
		                    local4 += 1

		                    System.Int32 length10 = string8.Length
		                endif
                        
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = _PrefabCollectionSystem2._PrefabGuidToEntityMap

		                System.Boolean boolean8 = .TryGetValue()

		                if (boolean8 == False)
                            goto INSN_1825604AC
                        endif

		                System.Boolean boolean9 = .HasComponent<ProjectM.RecipeOutputBuffer>()

		                if (boolean9 == False)
                            goto INSN_1825604AC
                        endif
		                LocalizedText achievement_Header3 = this.Achievement_Header
		                StunLocalization.LocalizationKey lKey_AchievementRecipe2 = this.LKey_AchievementRecipe

		                achievement_Header3.Set(lKey_AchievementRecipe2) //(LocalizationKey localizationKey)

		                Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer4 = achievement_Header3.GetBuffer<ProjectM.RecipeOutputBuffer>()

		                System.Int32 length11 = achievement_Header3.Length

		                if (length11 <= 0)
                            goto INSN_1825605C9
                        endif
		                ProjectM.GameDataSystem _GameDataSystem4 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem4.ManagedDataRegistry

		                ProjectM.RecipeOutputBuffer item5 = _GameDataSystem4.Item
		                ProjectM.PrefabGUID local101 = item5.Guid

		                System.Boolean boolean10 = _GameDataSystem4.TryGet<ProjectM.ManagedItemData>()

		                if (boolean10 == False)
                            goto INSN_182560470
                        endif
		                  = boolean10.

		                System.String string9 = StunLocalization.Localization.Get()

		                System.String string10 = System.String.Concat("", string9) //(String str0, String str1)

		                System.Int32 length12 = .Length

		                if (local4 >= length12)
                            goto INSN_182560470
                        endif

		                System.String string11 = System.String.Concat(string10, ", ") //(String str0, String str1)

		                INSN_182560470:
		                LocalizedText achievement_SubHeader3 = this.Achievement_SubHeader

		                achievement_SubHeader3.ForceSet(string11) //(String text)
		                local4 += 1

		                System.Int32 length13 = achievement_SubHeader3.Length

		                INSN_1825604AC:

		                System.Boolean boolean11 = .HasComponent<ProjectM.TechUnlockRecipeBuffer>()

		                if (boolean11 != False)
                            goto INSN_182560691
                        endif
		                ProjectM.GameDataSystem _GameDataSystem5 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry4 = _GameDataSystem5.ManagedDataRegistry

		                System.Boolean boolean12 = _GameDataSystem5.TryGet<ProjectM.ManagedBlueprintData>()

		                if (boolean12 != False)
                            goto INSN_182560642
                        endif
		                ProjectM.GameDataSystem _GameDataSystem6 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry5 = _GameDataSystem6.ManagedDataRegistry

		                System.Boolean boolean13 = _GameDataSystem6.TryGet<ProjectM.ManagedItemData>()

		                if (boolean13 != False)
                            goto INSN_1825605F6
                        endif

		                System.Boolean boolean14 = .HasComponent<ProjectM.VBloodConsumeSource>()

		                if (boolean14 == False)
                            goto INSN_1825605C9
                        endif

		                System.Boolean boolean15 = EntityManagerExtensions.TryGetComponentData<ProjectM.CharacterHUD>()

		                if (boolean15 == False)
                            goto INSN_1825605C9
                        endif
		                LocalizedText achievement_Header4 = this.Achievement_Header
		                StunLocalization.LocalizationKey lKey_VBloodUnlocks = this.LKey_VBloodUnlocks

		                achievement_Header4.Set(lKey_VBloodUnlocks) //(LocalizationKey localizationKey)
		                LocalizedText achievement_SubHeader4 = this.Achievement_SubHeader

		                achievement_SubHeader4.Set(lKey_VBloodUnlocks) //(LocalizationKey localizationKey)

		                INSN_1825605C9:
		                return

		                INSN_1825605F6:
		                LocalizedText achievement_Header5 = this.Achievement_Header
		                StunLocalization.LocalizationKey lKey_AchievementRecipe3 = this.LKey_AchievementRecipe

		                achievement_Header5.Set(lKey_AchievementRecipe3) //(LocalizationKey localizationKey)
		                LocalizedText achievement_SubHeader5 = this.Achievement_SubHeader
		                  = boolean15.

		                INSN_182560642:
		                LocalizedText achievement_Header6 = this.Achievement_Header
		                StunLocalization.LocalizationKey lKey_AchievementBlueprint2 = this.LKey_AchievementBlueprint

		                achievement_Header6.Set(lKey_AchievementBlueprint2) //(LocalizationKey localizationKey)
		                LocalizedText achievement_SubHeader6 = this.Achievement_SubHeader
		                  = boolean15.

		                INSN_182560691:

		                Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer> buffer5 = achievement_SubHeader6.GetBuffer<ProjectM.TechUnlockRecipeBuffer>()

		                Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer> buffer6 = .GetBuffer<ProjectM.TechUnlockBlueprintBuffer>()
		                LocalizedText achievement_Header7 = this.Achievement_Header
		                StunLocalization.LocalizationKey lKey_AchievementUnlocks = this.LKey_AchievementUnlocks

		                achievement_Header7.Set(lKey_AchievementUnlocks) //(LocalizationKey localizationKey)

		                System.Int32 length14 = achievement_Header7.Length

		                if (length14 <= 0)
                            goto INSN_182560816
                        endif

		                System.Int32 length15 = achievement_Header7.Length

		                if (length15 <= 0)
                            goto INSN_182560816
                        endif
		                ProjectM.GameDataSystem _GameDataSystem7 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry6 = _GameDataSystem7.ManagedDataRegistry

		                ProjectM.TechUnlockBlueprintBuffer item6 = _GameDataSystem7.Item
		                ProjectM.PrefabGUID local150 = item6.Guid

		                System.Boolean boolean16 = _GameDataSystem7.TryGet<ProjectM.ManagedBlueprintData>()

		                if (boolean16 == False)
                            goto INSN_1825607FA
                        endif
		                  = boolean16.
		                System.Int64 local153 = 1

		                System.String string12 = StunLocalization.Localization.Get(lKey_AchievementUnlocks, local153) //(LocalizationKey key, Boolean logIfNotExists)

		                System.String string13 = System.String.Concat("", string12) //(String str0, String str1)

		                System.Int32 length16 = .Length

		                System.Int32 length17 = .Length

		                if (length17 <= 0)
                            goto INSN_1825607FA
                        endif

		                System.String string14 = System.String.Concat(string13, ", ") //(String str0, String str1)

		                INSN_1825607FA:
		                local4 += 1

		                System.Int32 length18 = string13.Length

		                INSN_182560816:

		                System.Int32 length19 = string13.Length

		                if (length19 <= 0)
                            goto INSN_182560986
                        endif

		                System.Int32 length20 = string13.Length

		                if (length20 <= 0)
                            goto INSN_182560986
                        endif
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap3 = _PrefabCollectionSystem3._PrefabGuidToEntityMap

		                ProjectM.TechUnlockRecipeBuffer item7 = string13.Item
		                ProjectM.PrefabGUID local167 = item7.Guid

		                Unity.Entities.Entity item8 = .Item

		                Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer7 = .GetBuffer<ProjectM.RecipeOutputBuffer>()
		                ProjectM.GameDataSystem _GameDataSystem8 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry7 = _GameDataSystem8.ManagedDataRegistry
		                ulong local173 = 0

		                ProjectM.RecipeOutputBuffer item9 = _GameDataSystem8.Item
		                ProjectM.PrefabGUID local175 = item9.Guid

		                System.Boolean boolean17 = _GameDataSystem8.TryGet<ProjectM.ManagedItemData>()

		                if (boolean17 == False)
                            goto INSN_18256093E
                        endif
		                  = boolean17.

		                System.String string15 = StunLocalization.Localization.Get()

		                System.String string16 = System.String.Concat(string14, string15) //(String str0, String str1)

		                INSN_18256093E:

		                System.Int32 length21 = string14.Length

		                if (local4 >= length21)
                            goto INSN_18256096A
                        endif

		                System.String string17 = System.String.Concat(string16, ", ") //(String str0, String str1)

		                INSN_18256096A:
		                local4 += 1

		                System.Int32 length22 = string16.Length

		                INSN_182560986:

		                [instruction error - managed method being called is null]

		                if (length22 == 0)
                            goto INSN_182560A03
                        endif
		                ProjectM.GameDataSystem _GameDataSystem9 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry8 = _GameDataSystem9.ManagedDataRegistry

		                System.Boolean boolean18 = _GameDataSystem9.TryGet<ProjectM.ManagedTechData>()

		                if (boolean18 == False)
                            goto INSN_182560A03
                        endif

		                if ( == 0)
                            goto INSN_182560A03
                        endif
		                  = boolean18.

		                System.String string18 = StunLocalization.Localization.Get()

		                INSN_182560A03:
		                LocalizedText achievement_SubHeader7 = this.Achievement_SubHeader

		                achievement_SubHeader7.ForceSet(string18) //(String text)
		            endif
                    

		            ProjectM.AchievementData componentData = .GetComponentData<ProjectM.AchievementData>(item) //(Entity entity)
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem4 = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap4 = _PrefabCollectionSystem4._PrefabGuidToEntityMap
		            ProjectM.PrefabGUID local201 = componentData.Reward

		            Unity.Entities.Entity item10 = .Item
		            ProjectM.GameDataSystem _GameDataSystem10 = this._GameDataSystem

		            ProjectM.ManagedDataRegistry managedDataRegistry9 = _GameDataSystem10.ManagedDataRegistry

		            System.Boolean boolean19 = _GameDataSystem10.TryGet<ProjectM.ManagedAchievementData>()

		            if (boolean19 == False)
                        goto INSN_1825605C9
                    endif

		            System.Boolean boolean20 = .HasComponent<ProjectM.ChangeAbilityOnGameplayEvent>(item10) //(Entity entity)

		            if (boolean20 != False)
                        goto INSN_18256194E
                    endif

		            System.Boolean boolean21 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>(item10) //(Entity entity)

		            if (boolean21 == False)
                        goto INSN_1825616C3
                    endif

		            System.Boolean boolean22 = .HasComponent<ProjectM.ProgressionBookRecipeElement>(item10) //(Entity entity)

		            if (boolean22 == False)
                        goto INSN_1825616C3
                    endif

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> buffer8 = .GetBuffer<ProjectM.ProgressionBookBlueprintElement>()

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> buffer9 = .GetBuffer<ProjectM.ProgressionBookRecipeElement>()

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> buffer10 = .GetBuffer<ProjectM.ProgressionBookTechElement>()

		            this.FetchTechRewards()

		            System.Boolean isEmpty = this.IsEmpty

		            if (isEmpty != False)
                        goto INSN_182560DA6
                    endif

		            System.Int32 length23 = this.Length

		            if (length23 <= 0)
                        goto INSN_182560DA6
                    endif
		            LocalizedText achievement_Header8 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementShapeshift = this.LKey_AchievementShapeshift

		            achievement_Header8.Set(lKey_AchievementShapeshift) //(LocalizationKey localizationKey)
		            local4 += 48

		            System.Boolean isEmpty2 = local4.IsEmpty

		            if (isEmpty2 == False)
                        goto INSN_182560D6C
                    endif

		            System.Boolean isEmpty3 = local4.IsEmpty

		            if (isEmpty3 == False)
                        goto INSN_182560D6C
                    endif

		            System.Int32 length24 = local4.Length

		            if (length24 <= 0)
                        goto INSN_182560D4C
                    endif

		            ProjectM.ProgressionBookShapeshiftElement item11 = local4.Item
		            ProjectM.GameDataSystem _GameDataSystem11 = this._GameDataSystem
		            ProjectM.PrefabGUID local226 = item11.Shapeshift

		            ProjectM.ManagedDataRegistry managedDataRegistry10 = _GameDataSystem11.ManagedDataRegistry
		            System.Int32 local229 = local226.GuidHash

		            System.Boolean boolean23 = _GameDataSystem11.TryGet<ProjectM.ManagedAbilityGroupData>()

		            if (boolean23 == False)
                        goto INSN_182560CDA
                    endif
		              = boolean23.
		            System.Int64 local232 = 1

		            System.String string19 = StunLocalization.Localization.Get(lKey_AchievementShapeshift, local232) //(LocalizationKey key, Boolean logIfNotExists)

		            System.String string20 = System.String.Concat("", string19) //(String str0, String str1)

		            System.Int32 length25 = .Length

		            if (local4 >= length25)
                        goto INSN_182560D30
                    endif

		            System.String string21 = System.String.Concat(string20, ", ") //(String str0, String str1)

		            INSN_182560CDA:

		            System.String string22 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", string21) //(String format, Object arg0)

		            INSN_182560D30:
		            local4 += 1

		            System.Int32 length26 = .Length

		            INSN_182560D4C:
		            LocalizedText achievement_SubHeader8 = this.Achievement_SubHeader

		            achievement_SubHeader8.ForceSet(string21) //(String text)

		            INSN_182560D6C:

		            System.Boolean isEmpty4 = achievement_SubHeader8.IsEmpty
		            LocalizedText achievement_SubHeader9 = this.Achievement_SubHeader

		            if (isEmpty4 == False)
                        goto INSN_1825616AB
                    endif
		              = local4.

		            INSN_182560DA6:

		            System.Int32 length27 = achievement_SubHeader9.Length

		            System.Boolean isEmpty5 = achievement_SubHeader9.IsEmpty

		            if (isEmpty5 != False)
                        goto INSN_182560DEA
                    endif

		            System.Int32 length28 = achievement_SubHeader9.Length

		            INSN_182560DEA:

		            System.Int32 length29 = achievement_SubHeader9.Length

		            System.Boolean isEmpty6 = achievement_SubHeader9.IsEmpty

		            if (isEmpty6 != False)
                        goto INSN_182560E2A
                    endif

		            System.Int32 length30 = achievement_SubHeader9.Length

		            INSN_182560E2A:
		            LocalizedText achievement_Header9 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementPerk2 = this.LKey_AchievementPerk

		            achievement_Header9.Set(lKey_AchievementPerk2) //(LocalizationKey localizationKey)
		            local4 += 48

		            System.Boolean isEmpty7 = local4.IsEmpty
		            LocalizedText achievement_SubHeader10 = this.Achievement_SubHeader

		            if (isEmpty7 == False)
                        goto INSN_182560D86
                    endif

		            achievement_SubHeader10.ForceSet("") //(String text)
		            LocalizedText achievement_Header10 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementRecipe4 = this.LKey_AchievementRecipe

		            achievement_Header10.Set(lKey_AchievementRecipe4) //(LocalizationKey localizationKey)
		            local4 += 48

		            System.Boolean isEmpty8 = local4.IsEmpty

		            if (isEmpty8 == False)
                        goto INSN_182561691
                    endif

		            System.Boolean isEmpty9 = local4.IsEmpty

		            if (isEmpty9 == False)
                        goto INSN_182561691
                    endif

		            System.Int32 length31 = local4.Length

		            if (length31 <= 0)
                        goto INSN_182561119
                    endif

		            ProjectM.ProgressionBookRecipeElement item12 = local4.Item
		            ProjectM.PrefabGUID local269 = item12.Recipe
		            ProjectM.GameDataSystem _GameDataSystem12 = this._GameDataSystem
		            System.Int32 local272 = local269.GuidHash

		            System.Boolean boolean24 = local4.TryGetValue()

		            if (boolean24 == False)
                        goto INSN_1825610A7
                    endif

		            System.Boolean boolean25 = .HasComponent<ProjectM.RecipeOutputBuffer>()

		            if (boolean25 == False)
                        goto INSN_1825610A7
                    endif

		            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer11 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		            System.Int32 length32 = .Length

		            if (length32 <= 0)
                        goto INSN_1825610FD
                    endif
		            ProjectM.GameDataSystem _GameDataSystem13 = this._GameDataSystem

		            ProjectM.ManagedDataRegistry managedDataRegistry11 = _GameDataSystem13.ManagedDataRegistry

		            ProjectM.RecipeOutputBuffer item13 = _GameDataSystem13.Item
		            ProjectM.PrefabGUID local281 = item13.Guid

		            System.Boolean boolean26 = _GameDataSystem13.TryGet<ProjectM.ManagedItemData>()

		            if (boolean26 == False)
                        goto INSN_182561088
                    endif
		              = boolean26.

		            System.String string23 = StunLocalization.Localization.Get()

		            System.String string24 = System.String.Concat("", string23) //(String str0, String str1)

		            System.Int32 length33 = .Length

		            if (local4 >= length33)
                        goto INSN_182561088
                    endif

		            System.String string25 = System.String.Concat(string24, ", ") //(String str0, String str1)

		            INSN_182561088:
		            local4 += 1

		            System.Int32 length34 = string24.Length

		            INSN_1825610A7:

		            System.String string26 = System.String.Format("Couldn't find Recipe Prefab for guid {0}", length34) //(String format, Object arg0)

		            UnityEngine.Debug.LogWarning(string26) //(Object message)

		            INSN_1825610FD:
		            local4 += 1

		            System.Int32 length35 = string26.Length

		            INSN_182561119:

		            System.Boolean isEmpty10 = string26.IsEmpty

		            if (isEmpty10 != False)
                        goto INSN_182560D4C
                    endif

		            System.Int32 length36 = string26.Length

		            if (length36 <= 0)
                        goto INSN_182560D4C
                    endif

		            ProjectM.TechUnlockRecipeBuffer item14 = string26.Item
		            ProjectM.PrefabGUID local300 = item14.Guid
		            ProjectM.GameDataSystem _GameDataSystem14 = this._GameDataSystem
		            System.Int32 local303 = local300.GuidHash

		            System.Boolean boolean27 = string26.TryGetValue()

		            if (boolean27 == False)
                        goto INSN_1825612E7
                    endif

		            System.Boolean boolean28 = .HasComponent<ProjectM.RecipeOutputBuffer>()

		            if (boolean28 == False)
                        goto INSN_1825612E7
                    endif

		            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer12 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		            System.Int32 length37 = .Length

		            if (length37 <= 0)
                        goto INSN_18256133D
                    endif
		            ProjectM.GameDataSystem _GameDataSystem15 = this._GameDataSystem

		            ProjectM.ManagedDataRegistry managedDataRegistry12 = _GameDataSystem15.ManagedDataRegistry

		            ProjectM.RecipeOutputBuffer item15 = _GameDataSystem15.Item
		            ProjectM.PrefabGUID local312 = item15.Guid

		            System.Boolean boolean29 = _GameDataSystem15.TryGet<ProjectM.ManagedItemData>()

		            if (boolean29 == False)
                        goto INSN_1825612C8
                    endif
		              = boolean29.

		            System.String string27 = StunLocalization.Localization.Get()

		            System.String string28 = System.String.Concat(string25, string27) //(String str0, String str1)

		            System.Int32 length38 = string25.Length

		            if (local4 >= length38)
                        goto INSN_1825612C8
                    endif

		            System.String string29 = System.String.Concat(string28, ", ") //(String str0, String str1)

		            INSN_1825612C8:
		            local4 += 1

		            System.Int32 length39 = string28.Length

		            INSN_1825612E7:

		            System.String string30 = System.String.Format("Couldn't find Recipe Prefab for guid {0}", length39) //(String format, Object arg0)

		            UnityEngine.Debug.LogWarning(string30) //(Object message)

		            INSN_18256133D:
		            local4 += 1

		            System.Int32 length40 = string30.Length
		            LocalizedText achievement_Header11 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementBlueprint3 = this.LKey_AchievementBlueprint

		            achievement_Header11.Set(lKey_AchievementBlueprint3) //(LocalizationKey localizationKey)
		            local4 += 48

		            System.Boolean isEmpty11 = local4.IsEmpty

		            if (isEmpty11 == False)
                        goto INSN_182561691
                    endif

		            System.Boolean isEmpty12 = local4.IsEmpty

		            if (isEmpty12 == False)
                        goto INSN_182561691
                    endif
		            LocalizedText achievement_Header12 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementBlueprint4 = this.LKey_AchievementBlueprint

		            achievement_Header12.Set(lKey_AchievementBlueprint4) //(LocalizationKey localizationKey)

		            System.Int32 length41 = achievement_Header12.Length

		            if (length41 <= 0)
                        goto INSN_18256152C
                    endif

		            ProjectM.ProgressionBookBlueprintElement item16 = achievement_Header12.Item
		            ProjectM.GameDataSystem _GameDataSystem16 = this._GameDataSystem
		            ProjectM.PrefabGUID local341 = item16.Blueprint

		            ProjectM.ManagedDataRegistry managedDataRegistry13 = _GameDataSystem16.ManagedDataRegistry
		            System.Int32 local344 = local341.GuidHash

		            System.Boolean boolean30 = _GameDataSystem16.TryGet<ProjectM.ManagedBlueprintData>()

		            if (boolean30 == False)
                        goto INSN_1825614BA
                    endif
		              = boolean30.
		            System.Int64 local347 = 1

		            System.String string31 = StunLocalization.Localization.Get(lKey_AchievementBlueprint4, local347) //(LocalizationKey key, Boolean logIfNotExists)

		            System.String string32 = System.String.Concat("", string31) //(String str0, String str1)

		            System.Int32 length42 = .Length

		            if (local4 >= length42)
                        goto INSN_182561510
                    endif

		            System.String string33 = System.String.Concat(string32, ", ") //(String str0, String str1)

		            INSN_1825614BA:

		            System.String string34 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", string33) //(String format, Object arg0)

		            UnityEngine.Debug.LogWarning(string34) //(Object message)

		            INSN_182561510:
		            local4 += 1

		            System.Int32 length43 = string34.Length

		            INSN_18256152C:

		            System.Boolean isEmpty13 = string34.IsEmpty

		            if (isEmpty13 != False)
                        goto INSN_182560D4C
                    endif

		            System.Int32 length44 = string34.Length

		            if (length44 <= 0)
                        goto INSN_182560D4C
                    endif

		            ProjectM.TechUnlockBlueprintBuffer item17 = string34.Item
		            ProjectM.GameDataSystem _GameDataSystem17 = this._GameDataSystem
		            ProjectM.PrefabGUID local362 = item17.Guid

		            ProjectM.ManagedDataRegistry managedDataRegistry14 = _GameDataSystem17.ManagedDataRegistry
		            System.Int32 local365 = local362.GuidHash

		            System.Boolean boolean31 = _GameDataSystem17.TryGet<ProjectM.ManagedBlueprintData>()

		            if (boolean31 == False)
                        goto INSN_18256161A
                    endif
		              = boolean31.
		            System.Int64 local368 = 1

		            System.String string35 = StunLocalization.Localization.Get(lKey_AchievementBlueprint4, local368) //(LocalizationKey key, Boolean logIfNotExists)

		            System.String string36 = System.String.Concat(string33, string35) //(String str0, String str1)

		            System.Int32 length45 = string33.Length

		            if (local4 >= length45)
                        goto INSN_182561670
                    endif

		            System.String string37 = System.String.Concat(string36, ", ") //(String str0, String str1)

		            INSN_18256161A:

		            System.String string38 = System.String.Format("Couldn't find BlueprintDataComponent for guid {0}", string37) //(String format, Object arg0)

		            UnityEngine.Debug.LogWarning(string38) //(Object message)

		            INSN_182561670:
		            local4 += 1

		            System.Int32 length46 = string38.Length

		            INSN_182561691:

		            System.Boolean isEmpty14 = string38.IsEmpty
		            LocalizedText achievement_SubHeader11 = this.Achievement_SubHeader

		            if (isEmpty14 != False)
                        goto INSN_182560D86
                    endif

		            INSN_1825616AB:

		            INSN_1825616C3:

		            System.Boolean boolean32 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionGainXPLevelWisdom>()

		            if (boolean32 == False)
                        goto INSN_1825605C9
                    endif

		            if (local4 == 0)
                        goto INSN_182561884
                    endif

		            if (local4 == 0)
                        goto INSN_182561808
                    endif

		            if (local4 == 0)
                        goto INSN_182561789
                    endif

		            if (local4 != 1)
                        goto INSN_1825605C9
                    endif
		            LocalizedText achievement_Header13 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementEssence = this.LKey_AchievementEssence

		            achievement_Header13.Set(lKey_AchievementEssence) //(LocalizationKey localizationKey)
		            System.Int64 local386 = 1
		            StunLocalization.LocalizedKeyValue[] local389 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		            INSN_182561789:
		            LocalizedText achievement_Header14 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementWisdom = this.LKey_AchievementWisdom

		            achievement_Header14.Set(lKey_AchievementWisdom) //(LocalizationKey localizationKey)
		            System.Int64 local395 = 1
		            StunLocalization.LocalizedKeyValue[] local398 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		            INSN_182561808:
		            LocalizedText achievement_Header15 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementExperience = this.LKey_AchievementExperience

		            achievement_Header15.Set(lKey_AchievementExperience) //(LocalizationKey localizationKey)
		            System.Int64 local404 = 1
		            StunLocalization.LocalizedKeyValue[] local407 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()

		            INSN_182561884:
		            LocalizedText achievement_Header16 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementMaxLevels = this.LKey_AchievementMaxLevels

		            achievement_Header16.Set(lKey_AchievementMaxLevels) //(LocalizationKey localizationKey)
		            System.Int64 local413 = 1
		            LocalizedText achievement_SubHeader12 = this.Achievement_SubHeader
		            StunLocalization.LocalizationKey lKey_AchievementMaxLevelsText = this.LKey_AchievementMaxLevelsText
		            StunLocalization.LocalizedKeyValue[] local416 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		            local416[0] = constant441
		            local416[0] = local420
		            local416[0] = local421
		            local416[0] = local422

		            achievement_SubHeader12.Set(lKey_AchievementMaxLevelsText, local416) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		            INSN_18256194E:

		            Unity.Entities.DynamicBuffer`1<ProjectM.ChangeAbilityOnGameplayEvent> buffer13 = achievement_SubHeader12.GetBuffer<ProjectM.ChangeAbilityOnGameplayEvent>(local4) //(Entity entity)

		            T item18 = .Item
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem5 = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap5 = _PrefabCollectionSystem5._PrefabGuidToEntityMap

		            Unity.Entities.Entity item19 = .Item

		            System.Boolean boolean33 = local4.HasComponent<ProjectM.AbilityTooltipData>(item19) //(Entity entity)

		            if (boolean33 == False)
                        goto INSN_1825605C9
                    endif

		            ProjectM.AbilityTooltipData componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>()
		            LocalizedText achievement_Header17 = this.Achievement_Header
		            StunLocalization.LocalizationKey lKey_AchievementAbility = this.LKey_AchievementAbility

		            achievement_Header17.Set(lKey_AchievementAbility) //(LocalizationKey localizationKey)
		            LocalizedText achievement_SubHeader13 = this.Achievement_SubHeader
		            local4 += 48

		            System.Boolean isEmpty15 = local4.IsEmpty

		            if (isEmpty15 == False)
                        goto INSN_182561A42
                    endif
		            StunLocalization.LocalizationKey name = componentData2.Name

		            INSN_182561A42:
		              = local4.
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDParent
	System.Void .ctor()

		base..ctor()
		return



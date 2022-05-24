Type: ProjectM.UI.AchievementsParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: AllAchievementsCollection
		Type: ProjectM.UI.AchievementsCollection
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AchievementEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.AchievementEntry>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LayoutGroup
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: NormalSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HeaderParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: HoverBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BackgroundMotion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ColorCode_None
		Type: System.String
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ColorCode_Progress
		Type: System.String
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ColorCode_Completed
		Type: System.String
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LKey_RewardAbility
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LKey_RewardMaxLevel
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: LKey_RewardExperience
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LKey_RewardWisdom
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: LKey_RewardRecipe
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LKey_RewardBlueprint
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: LKey_RewardPerk
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_RewardEssence
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LKey_HuntVBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_VBloodFlavor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Field: Settings
		Type: ProjectM.UI.JournalSettings
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <AllEntriesData>k__BackingField
		Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
		Offset in Defining Type: 0x120
		Has Default: False

	Field: <AllVBloods>k__BackingField
		Type: System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting>
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <AchievementSubTasksInProgress>k__BackingField
		Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
		Offset in Defining Type: 0x130
		Has Default: False

	Field: <AchievementsClaimed>k__BackingField
		Type: System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement>
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <AchievementsDiscovered>k__BackingField
		Type: System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <ClosestVBloodSourceAchievement>k__BackingField
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <TrackVBloodSource>k__BackingField
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14C
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _SortedAchievements
		Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
		Offset in Defining Type: 0x170
		Has Default: False

	Field: TrackVBloodEntry
		Type: System.Nullable`1<ProjectM.AchievementEntryData>
		Offset in Defining Type: 0x178
		Has Default: False

	Method: get_AllEntriesData:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
		File Offset 0x011DA2F0
		Ram Offset 0x1811db4f0
		Virtual Method Slot: 65535

	Method: set_AllEntriesData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551440
		Ram Offset 0x182552640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
			Default Value: 
	Method: get_AllVBloods:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting>
		File Offset 0x02551060
		Ram Offset 0x182552260
		Virtual Method Slot: 65535

	Method: set_AllVBloods:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551450
		Ram Offset 0x182552650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting>
			Default Value: 
	Method: get_AchievementSubTasksInProgress:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
		File Offset 0x02551050
		Ram Offset 0x182552250
		Virtual Method Slot: 65535

	Method: set_AchievementSubTasksInProgress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEE660
		Ram Offset 0x180fef860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
			Default Value: 
	Method: get_AchievementsClaimed:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement>
		File Offset 0x012BA3C0
		Ram Offset 0x1812bb5c0
		Virtual Method Slot: 65535

	Method: set_AchievementsClaimed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551430
		Ram Offset 0x182552630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement>
			Default Value: 
	Method: get_AchievementsDiscovered:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement>
		File Offset 0x023EE800
		Ram Offset 0x1823efa00
		Virtual Method Slot: 65535

	Method: set_AchievementsDiscovered:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EE8D0
		Ram Offset 0x1823efad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement>
			Default Value: 
	Method: get_ClosestVBloodSourceAchievement:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02551070
		Ram Offset 0x182552270
		Virtual Method Slot: 65535

	Method: set_ClosestVBloodSourceAchievement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551460
		Ram Offset 0x182552660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: get_TrackVBloodSource:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02551420
		Ram Offset 0x182552620
		Virtual Method Slot: 65535

	Method: set_TrackVBloodSource:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551470
		Ram Offset 0x182552670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: get_IsClaimButtonHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02551220
		Ram Offset 0x182552420
		Virtual Method Slot: 65535

	Method: get_IsBackgroundHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02551080
		Ram Offset 0x182552280
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0254F180
		Ram Offset 0x182550380
		Virtual Method Slot: 4

	Method: ClaimButtonEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: ClaimButtonExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02550260
		Ram Offset 0x182551460
		Virtual Method Slot: 65535

	Method: TryFillEntry:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0254F400
		Ram Offset 0x182550600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementEntry
			Type: ProjectM.UI.AchievementEntry
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: progressionUnlocked
			Type: System.Int32
			Default Value: -1
	Method: IsPrioritizationOrder:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0254EF40
		Ram Offset 0x182550140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UpdateAchievementOrderBasedOnCompleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0254F7D0
		Ram Offset 0x1825509d0
		Virtual Method Slot: 65535

	Method: IsDependencyClear:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0254EE60
		Ram Offset 0x182550060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsAchievementCompletedV2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0254EAA0
		Ram Offset 0x18254fca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsSubTaskCompleted:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0254F090
		Ram Offset 0x182550290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: requiredCompletedCount
			Type: System.Int32
			Default Value: 
	Method: IsAchievementClaimedV2:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0254E900
		Ram Offset 0x18254fb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: Initialize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0254E840
		Ram Offset 0x18254fa40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: uIDataSystem
			Type: ProjectM.UI.UIDataSystem
			Default Value: 
	Method: IsAchievementDiscovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x0254ECC0
		Ram Offset 0x18254fec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02550F40
		Ram Offset 0x182552140
		Virtual Method Slot: 65535

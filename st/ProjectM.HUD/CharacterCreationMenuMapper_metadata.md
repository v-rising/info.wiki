Type: ProjectM.UI.CharacterCreationMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.CharacterCreationMenuMapper/MinMax
		ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CustomizationBrowser
		Type: ProjectM.CustomizationBrowser
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CharacterCreationScreen
		Type: ProjectM.UI.CharacterCreationScreen
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CustomizationSettings
		Type: ProjectM.CharacterCustomizationSettings
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LocalUserAccessor
		Type: SingletonAccessor`1<ProjectM.Network.LocalUser>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _LocalCharacterAccessor
		Type: SingletonAccessor`1<ProjectM.Network.LocalCharacter>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CreateCharacterEventAccessor
		Type: SingletonAccessor`1<ProjectM.Network.CreateCharacterCacheData>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _GenderImageEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ImageGridSelectionEntry/Data>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SkintoneColorEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _EyeColorEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _HairColorEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _FaceString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _HairString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _FeatureString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _AccessoryString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _FaceIndexMaxValue
		Type: System.Int32
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _HairIndexMaxValue
		Type: System.Int32
		Offset in Defining Type: 0x14C
		Has Default: False

	Field: _FeaturesIndexMaxValue
		Type: System.Int32
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _AccessoriesIndexMaxValue
		Type: System.Int32
		Offset in Defining Type: 0x154
		Has Default: False

	Field: _SelectedBodyTypeIndex
		Type: System.Int32
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _SkintoneColorIndex
		Type: System.Int32
		Offset in Defining Type: 0x15C
		Has Default: False

	Field: _EyeColorIndex
		Type: System.Int32
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _HairColorIndex
		Type: System.Int32
		Offset in Defining Type: 0x164
		Has Default: False

	Field: _FaceIndex
		Type: System.Int32
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _HairIndex
		Type: System.Int32
		Offset in Defining Type: 0x16C
		Has Default: False

	Field: _FeaturesIndex
		Type: System.Int32
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _AccessoriesIndex
		Type: System.Int32
		Offset in Defining Type: 0x174
		Has Default: False

	Field: _DefaultNameSet
		Type: System.Boolean
		Offset in Defining Type: 0x178
		Has Default: False

	Field: _RotationX
		Type: System.Single
		Offset in Defining Type: 0x17C
		Has Default: False

	Field: _RotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _IsDragging
		Type: System.Boolean
		Offset in Defining Type: 0x184
		Has Default: False

	Field: _WaitingForResponse
		Type: System.Boolean
		Offset in Defining Type: 0x185
		Has Default: False

	Field: _FailureReason
		Type: ProjectM.CreateCharacterFailureReason
		Offset in Defining Type: 0x188
		Has Default: False

	Field: _ValidNameResult
		Type: Project.Shared.ValidNameResult
		Offset in Defining Type: 0x18C
		Has Default: False

	Field: _CachedName
		Type: System.String
		Offset in Defining Type: 0x190
		Has Default: False

	Field: _NamesTaken
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x198
		Has Default: False

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: _UserContent
		Type: ProjectM.Shared.UserContentFlags
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: _MenuMode
		Type: ProjectM.UI.CharacterCreationMenuMode
		Offset in Defining Type: 0x1AC
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: _InteractBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: _HasDeactivatedMainCamera
		Type: System.Boolean
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: _HasDeactivatedLight
		Type: System.Boolean
		Offset in Defining Type: 0x1C1
		Has Default: False

	Field: _QuitByLeave
		Type: System.Boolean
		Offset in Defining Type: 0x1C2
		Has Default: False

	Field: _ValidIndices
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x200
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x210
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x218
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_15
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x230
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDA330
		Ram Offset 0x180edaf30
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDA9F0
		Ram Offset 0x180edb5f0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EDBD70
		Ram Offset 0x180edc970
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EDC200
		Ram Offset 0x180edce00
		Virtual Method Slot: 6

	Method: GetValidCollectionIndices:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA630
		Ram Offset 0x180edb230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: collection
			Type: ProjectM.FeaturesCollection
			Default Value: 
		Parameter 2:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EDC1B0
		Ram Offset 0x180edcdb0
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EDC590
		Ram Offset 0x180edd190
		Virtual Method Slot: 7

	Method: CheckDisableCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED9700
		Ram Offset 0x180eda300
		Virtual Method Slot: 65535

	Method: ToggleLight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD710
		Ram Offset 0x180ede310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: System.Boolean
			Default Value: 
	Method: DestroyBrowser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED9E90
		Ram Offset 0x180edaa90
		Virtual Method Slot: 65535

	Method: SaveCachedName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD2C0
		Ram Offset 0x180eddec0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EDC780
		Ram Offset 0x180edd380
		Virtual Method Slot: 13

	Method: SetDefaultLockIns:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD400
		Ram Offset 0x180ede000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screen
			Type: ProjectM.UI.CharacterCreationScreen
			Default Value: 
		Parameter 1:
			Name: bodyType
			Type: ProjectM.GenderType
			Default Value: 
	Method: InitializeMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDAA40
		Ram Offset 0x180edb640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.CharacterCreationMenu
			Default Value: 
	Method: GetValidFeaturesIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00EDA7F0
		Ram Offset 0x180edb3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: ProjectM.FeaturesCollection
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetValidFeaturesCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00EDA710
		Ram Offset 0x180edb310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: ProjectM.FeaturesCollection
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
	Method: GetUserContentFlags:
		Accessibility: Private
		Return Type: ProjectM.Shared.UserContentFlags
		File Offset 0x00EDA530
		Ram Offset 0x180edb130
		Virtual Method Slot: 65535

	Method: TrySetDefaultName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDDA60
		Ram Offset 0x180ede660
		Virtual Method Slot: 65535

	Method: UpdateModel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDF740
		Ram Offset 0x180ee0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: skintoneColorIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: faceIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: eyeColorIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: hairIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: hairColorIndex
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: featuresIndex
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: accessoryIndex
			Type: System.Int32
			Default Value: 
	Method: OnSkintoneColorChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDC1F0
		Ram Offset 0x180edcdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnEyeColorChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDC1C0
		Ram Offset 0x180edcdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnHairColorChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDC1E0
		Ram Offset 0x180edcde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetSelectionButtonInteractabe:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD6B0
		Ram Offset 0x180ede2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxValue
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: minMax
			Type: ProjectM.UI.CharacterCreationMenuMapper/MinMax
			Default Value: 
	Method: OnGenderChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDC1D0
		Ram Offset 0x180edcdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderIndex
			Type: System.Int32
			Default Value: 
	Method: FaceLeft_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA010
		Ram Offset 0x180edac10
		Virtual Method Slot: 65535

	Method: FaceRight_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA070
		Ram Offset 0x180edac70
		Virtual Method Slot: 65535

	Method: HairLeft_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA8E0
		Ram Offset 0x180edb4e0
		Virtual Method Slot: 65535

	Method: HairRight_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA940
		Ram Offset 0x180edb540
		Virtual Method Slot: 65535

	Method: FeaturesLeft_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA120
		Ram Offset 0x180edad20
		Virtual Method Slot: 65535

	Method: FeaturesRight_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDA180
		Ram Offset 0x180edad80
		Virtual Method Slot: 65535

	Method: AccessoriesLeft_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED95A0
		Ram Offset 0x180eda1a0
		Virtual Method Slot: 65535

	Method: AccessoriesRight_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED9600
		Ram Offset 0x180eda200
		Virtual Method Slot: 65535

	Method: Randomize_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDCC20
		Ram Offset 0x180edd820
		Virtual Method Slot: 65535

	Method: GetRandomValidFeature:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00EDA360
		Ram Offset 0x180edaf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: ProjectM.FeaturesCollection
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
	Method: FindNextValidIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00EDA230
		Ram Offset 0x180edae30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: ProjectM.FeaturesCollection
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: FindPrevValidIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00EDA2B0
		Ram Offset 0x180edaeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: ProjectM.FeaturesCollection
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: RefreshColorEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD100
		Ram Offset 0x180eddd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entries
			Type: System.Collections.Generic.List`1<ProjectM.UI.ColorGridSelectionEntry/Data>
			Default Value: 
		Parameter 1:
			Name: colorCollection
			Type: ProjectM.ColorCollection
			Default Value: 
		Parameter 2:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry, ProjectM.UI.ColorGridSelectionEntry/Data>
			Default Value: 
		Parameter 3:
			Name: normalizeColors
			Type: System.Boolean
			Default Value: 
	Method: NormalizeColor:
		Accessibility: Private
		Return Type: UnityEngine.Color
		File Offset 0x00EDB5C0
		Ram Offset 0x180edc1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: CreateButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED9AB0
		Ram Offset 0x180eda6b0
		Virtual Method Slot: 65535

	Method: DoneButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED9F50
		Ram Offset 0x180edab50
		Virtual Method Slot: 65535

	Method: CheckData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00ED96F0
		Ram Offset 0x180eda2f0
		Virtual Method Slot: 65535

	Method: CheckName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00ED9880
		Ram Offset 0x180eda480
		Virtual Method Slot: 65535

	Method: BackButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED96B0
		Ram Offset 0x180eda2b0
		Virtual Method Slot: 65535

	Method: CancelButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED96D0
		Ram Offset 0x180eda2d0
		Virtual Method Slot: 65535

	Method: ExitMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED96D0
		Ram Offset 0x180eda2d0
		Virtual Method Slot: 65535

	Method: ResponseOkButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD240
		Ram Offset 0x180edde40
		Virtual Method Slot: 65535

	Method: RandomNameButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDCC10
		Ram Offset 0x180edd810
		Virtual Method Slot: 65535

	Method: SetRandomName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDD4F0
		Ram Offset 0x180ede0f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDF760
		Ram Offset 0x180ee0360
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__50_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDDB50
		Ram Offset 0x180ede750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.CharacterCreationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__50_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDDBB0
		Ram Offset 0x180ede7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: customization
			Type: ProjectM.CustomizationFeatures
			Default Value: 
	Method: <OnUpdate>b__58_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDDC40
		Ram Offset 0x180ede840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: response
			Type: ProjectM.Network.CreateCharacterResponseEvent
			Default Value: 
	Method: <OnUpdate>b__58_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EDDC80
		Ram Offset 0x180ede880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.CharacterCreationMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00EDB6B0
		Ram Offset 0x180edc2b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EDF1C0
		Ram Offset 0x180edfdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EDF320
		Ram Offset 0x180edff20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EDF480
		Ram Offset 0x180ee0080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EDF5E0
		Ram Offset 0x180ee01e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
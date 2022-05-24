Type: BlueprintDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 count = component.Count
		ProjectM.Sequencer.SequenceField editSequenceField = this.EditSequenceField

		ProjectM.SequenceGUID sequenceGUID = this.GetSequenceGUID(editSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField invalidEditSequenceField = this.InvalidEditSequenceField

		ProjectM.SequenceGUID sequenceGUID2 = this.GetSequenceGUID(invalidEditSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField placeSequenceField = this.PlaceSequenceField

		ProjectM.SequenceGUID sequenceGUID3 = this.GetSequenceGUID(placeSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField invalidPlaceSequenceField = this.InvalidPlaceSequenceField

		ProjectM.SequenceGUID sequenceGUID4 = this.GetSequenceGUID(invalidPlaceSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField buildingSequenceField = this.BuildingSequenceField

		ProjectM.SequenceGUID sequenceGUID5 = this.GetSequenceGUID(buildingSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField dismantledSequenceField = this.DismantledSequenceField

		ProjectM.SequenceGUID sequenceGUID6 = this.GetSequenceGUID(dismantledSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField destroyedSequenceField = this.DestroyedSequenceField

		ProjectM.SequenceGUID sequenceGUID7 = this.GetSequenceGUID(destroyedSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField repairedSequenceField = this.RepairedSequenceField

		ProjectM.SequenceGUID sequenceGUID8 = this.GetSequenceGUID(repairedSequenceField, conversionSystem) //(SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		System.Single dismantleFraction = this.DismantleFraction
		System.Boolean isStartBlueprint = this.IsStartBlueprint
		System.Boolean isInventoryItemBuilding = this.IsInventoryItemBuilding
		System.Boolean exitBuildModeWhenBuilt = this.ExitBuildModeWhenBuilt
		System.Boolean requiresLineOfSight = this.RequiresLineOfSight
		System.Boolean requiresSuccessfullPathfinding = this.RequiresSuccessfullPathfinding
		dismantleFraction = local34

		System.Boolean boolean = .AddComponentData<ProjectM.BlueprintData>()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> variations = this.Variations

		if (variations != 0)

		    if ( > local4)

		        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionDependencyElement> dynamicBuffer = .AddBuffer<ProjectM.ProgressionDependencyElement>()
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> variations2 = this.Variations
		        System.Func`2<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>,System.Boolean> <>9__28_0 = ProjectM.BlueprintDataComponent/<>c.<>9__28_0

		        if (<>9__28_0 == 0)
		            ProjectM.BlueprintDataComponent/<>c <>c = ProjectM.BlueprintDataComponent/<>c.<>9
		            System.Func`2<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>,System.Boolean> func = new System.Func`2<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>,System.Boolean>()

		            func..ctor(<>c, {'<Convert>b__28_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.BlueprintDataComponent/<>c.<>9 = func
		        endif
                

		        System.Collections.Generic.IEnumerable`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> iEnumerable = System.Linq.Enumerable.Where<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>>(variations2, <>9__28_0) //(IEnumerable`1 source, Func`2 predicate)

		        if (iEnumerable == 0)
                    goto INSN_181DF6FE3
                endif

		        if (local4 < local51)
		            local4 += local4

		            if (local4 == local51)
                        goto INSN_181DF6FCC
                    endif
		            local4 += 1
		        endif
                
		          = iEnumerable.

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = .Add(iEnumerable) //(T elem)
		    endwhile
            
		    goto INSN_181DF7401
            
		    iEnumerable += iEnumerable
		    int32 += 312
		    int32 += constant62

		    INSN_181DF6FE3:

		    if (iEnumerable == 0)
                goto INSN_181DF7044
            endif

		    INSN_181DF7044:

		    if (local55 != 0)
                goto INSN_181DF7407
            endif
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.BlueprintRequirementBuffer>()
		ProjectM.BlueprintDataComponent/BlueprintRequirement[] requirements = this.Requirements

		while (local4 < requirements.Length)
		    System.Int32 0 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)
		        ProjectM.BlueprintDataComponent/BlueprintRequirement[] requirements2 = this.Requirements

		        ProjectM.PrefabGuidComponent component2 = requirements.GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.BlueprintDataComponent/BlueprintRequirement[] requirements3 = this.Requirements
		        System.Int32 0 = 0

		        System.Int32 count2 = component2.Count

		        System.Int32 int322 = .Add(count2) //(T elem)
		    endif
            
		    local4 += 1
		    ProjectM.BlueprintDataComponent/BlueprintRequirement[] requirements4 = this.Requirements
		endwhile
        
		ProjectM.Shared.UserContentFlags requiresUserContentFlags = this.RequiresUserContentFlags

		if (requiresUserContentFlags == 0)
            goto INSN_181DF71AF
        endif

		System.Boolean boolean3 = .AddComponentData<ProjectM.ProgressionUserContentDependency>()

		INSN_181DF71AF:
		System.Single dismantleTime = this.DismantleTime
		System.Boolean skipDismantleTimeIfReplaced = this.SkipDismantleTimeIfReplaced
		ulong local76 = 0

		System.Boolean boolean4 = .AddComponentData<ProjectM.DismantleDestroyData>()

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local85 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(parent, local85) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_181DF737E
        endif
		ProjectM.ManagedBlueprintData managedBlueprintData = new ProjectM.ManagedBlueprintData()

		managedBlueprintData..ctor()
		StunLocalization.LocalizationKey name = this.Name
		managedBlueprintData.Name = name
		ProjectM.UI.LocalizedStringBuilder descriptionBuilder = this.DescriptionBuilder

		UnityEngine.GameObject gameObject2 = base.gameObject

		ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase = .Convert()
		managedBlueprintData.Description = constant113
		UnityEngine.Sprite icon = this.Icon
		managedBlueprintData.Icon = icon
		ProjectM.BlueprintType type = this.Type
		managedBlueprintData.Type = type
		ProjectM.CastleLimitedType limitedType = this.LimitedType
		managedBlueprintData.LimitedType = limitedType

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedBlueprintData>()

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.BlueprintData>()

		INSN_181DF737E:

		System.Boolean boolean6 = .AddComponent<ProjectM.CastleBuilding.Placement.RestrictPlacementToMapZones>(entity) //(Entity entity)

		System.Boolean boolean7 = .AddComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		System.Boolean boolean8 = .AddComponentData<ProjectM.CastleBuilding.CastleBuildingMaxRange>()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181DF7401:
		throw new System.NullReferenceException()

		INSN_181DF7407:



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent
	ProjectM.SequenceGUID GetSequenceGUID(ProjectM.Sequencer.SequenceField sequenceField, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sequence, local7) //(Object x, Object y)

		if (boolean != False)

		    sequenceField.Convert()
		endif
        
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.DismantleDestroyData>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleHeartConnection>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		  = context.

		ProjectM.ContentTesting.MaterialTests.TestFadeOutSupport()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent
	System.Void .ctor()
		this.DismantleTime = 0.5
		this.DismantleFraction = 0.5
		this.FullDismantleTime = 300
		this.MaxRange = 180

		base..ctor()
		return



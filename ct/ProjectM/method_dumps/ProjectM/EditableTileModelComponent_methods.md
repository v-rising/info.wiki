Type: EditableTileModelComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EditableTileModelComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent dismantleAbility = this.DismantleAbility
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(dismantleAbility, local8) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent dismantleAbility2 = this.DismantleAbility

		    System.Int32 guidHash = dismantleAbility2.GuidHash
		endif
        
		ProjectM.PrefabGuidComponent placeAbility = this.PlaceAbility
		ulong local15 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(placeAbility, local15) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1824FB76B
        endif
		ProjectM.PrefabGuidComponent placeAbility2 = this.PlaceAbility

		System.Int32 guidHash2 = placeAbility2.GuidHash

		INSN_1824FB76B:
		ProjectM.PrefabGuidComponent repairAbility = this.RepairAbility
		ulong local21 = 0
		ulong local22 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(repairAbility, local22) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1824FB7B6
        endif
		ProjectM.PrefabGuidComponent repairAbility2 = this.RepairAbility

		System.Int32 guidHash3 = repairAbility2.GuidHash

		INSN_1824FB7B6:
		System.Boolean canRotateDuringBuild = this.CanRotateDuringBuild
		System.Boolean canMoveAfterBuild = this.CanMoveAfterBuild
		System.Boolean canRotateAfterBuild = this.CanRotateAfterBuild
		System.Boolean canDismantle = this.CanDismantle
		  = .

		System.Boolean boolean4 = .AddComponentData<ProjectM.EditableTileModel>(entity, local21) //(Entity entity, T componentData)
		ProjectM.Sequencer.SequenceField isEditedSequenceField = this.IsEditedSequenceField

		ProjectM.SequenceGUID sequenceGUID = isEditedSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField hoveredCanBeEditedSequenceField = this.HoveredCanBeEditedSequenceField

		ProjectM.SequenceGUID sequenceGUID2 = hoveredCanBeEditedSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField hoveredOnlyDismantleSequenceField = this.HoveredOnlyDismantleSequenceField

		ProjectM.SequenceGUID sequenceGUID3 = hoveredOnlyDismantleSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField hoveredBlockedSequenceField = this.HoveredBlockedSequenceField

		ProjectM.SequenceGUID sequenceGUID4 = hoveredBlockedSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField dismantlingSequenceField = this.DismantlingSequenceField

		ProjectM.SequenceGUID sequenceGUID5 = dismantlingSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField repairingSequenceField = this.RepairingSequenceField

		ProjectM.SequenceGUID sequenceGUID6 = repairingSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local54 = 0

		[instruction error - managed method being called is null]
		ulong local57 = 0

		[instruction error - managed method being called is null]
		ulong local58 = 0

		[instruction error - managed method being called is null]
		ulong local59 = 0

		[instruction error - managed method being called is null]
		ulong local60 = 0

		[instruction error - managed method being called is null]
		ulong local61 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean5 = local61.AddComponentData<ProjectM.EditableTileModel_Client>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EditableTileModelComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EditableTileModel>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EditableTileModelComponent
	static System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> issues)
		  = context.

		ProjectM.EditableTileModelComponent component = .GetComponent<ProjectM.EditableTileModelComponent>()
		  = context.

		ProjectM.CastleBuilding.CastleFloorComponent component2 = .GetComponent<ProjectM.CastleBuilding.CastleFloorComponent>()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local5) //(Object x, Object y)

		if (boolean == False)
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component2, local8) //(Object x, Object y)

		    if (boolean2 == False)
		          = context.

		        ProjectM.CastleBuilding.CastleHeartComponent component3 = component2.GetComponent<ProjectM.CastleBuilding.CastleHeartComponent>()
		        ulong local12 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component3, local12) //(Object x, Object y)

		        if (boolean3 == False)

		            if (component.CanRotateAfterBuild == boolean3)

		                if (component.CanMoveAfterBuild != boolean3)
		                endif
                        
		                ulong local15 = 0
		                System.Int32 18 = 18

		                ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(18, "CastleFloors can not have 'CanMoveAfterBuild' or 'CanRotateAfterBuild' set to true. Please make sure they are all set to false in EditableTileModel.", local15) //(IssueCategory category, String title, Object asset)

		                issues.Add(contentIssue) //(T item)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EditableTileModelComponent
	System.Void .ctor()
		this.CanRotateDuringBuild = True

		base..ctor()
		return



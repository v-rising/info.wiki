Type: BloodAltarAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField unlockGuid = this.UnlockGuid
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.SequenceGUID sequenceGUID = unlockGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.BuffComponent> trackBuffComponent = this.TrackBuffComponent

		System.Boolean isReferenceSet = trackBuffComponent.IsReferenceSet

		if (isReferenceSet != False)
		    ProjectM.WeakAssetReference`1<ProjectM.BuffComponent> trackBuffComponent2 = this.TrackBuffComponent

		    ProjectM.PrefabGUID prefabGUID = trackBuffComponent2.GetPrefabGUID()
		else
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean = .AddComponentData<ProjectM.BloodAltar>()

		Unity.Entities.DynamicBuffer`1<ProjectM.BloodHuntBuffer> dynamicBuffer = .AddBuffer<ProjectM.BloodHuntBuffer>()
		ProjectM.BloodAltarAuthoring/BloodHuntArray bloodHunts = this.BloodHunts

		System.Int32 length = bloodHunts.Length

		if (local6 >= length)
            goto INSN_1847B5A04
        endif
		ProjectM.BloodAltarAuthoring/BloodHuntArray bloodHunts2 = this.BloodHunts

		ProjectM.PrefabGuidComponent item = bloodHunts2.Item
		ulong local24 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(item, local24) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1847B59F2
        endif

		System.Int32 guidHash = item.GuidHash

		System.Int32 int32 = .Add(guidHash) //(T elem)

		INSN_1847B59F2:
		ProjectM.BloodAltarAuthoring/BloodHuntArray bloodHunts3 = this.BloodHunts
		local6 += 1

		INSN_1847B5A04:

		Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.InventoryBuffer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.BloodHuntBuffer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarAuthoring
	System.Void .ctor()

		base..ctor()
		return



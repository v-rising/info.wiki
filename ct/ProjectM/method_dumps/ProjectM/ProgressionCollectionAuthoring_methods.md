Type: ProgressionCollectionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionCollectionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField vBloodUnlockedSequenceField = this.VBloodUnlockedSequenceField

		if (vBloodUnlockedSequenceField != 0)

		    ProjectM.SequenceGUID sequenceGUID = vBloodUnlockedSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    System.Int32 local7 = sequenceGUID.GuidHash

		    System.Boolean boolean = .AddComponentData<ProjectM.VBloodProgressionUnlockData>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> dynamicBuffer = .AddBuffer<ProjectM.UnlockedProgressionElement>()
		ProjectM.DefaultUnlockedProgressionAuthoring defaultUnlockedProgression = this.DefaultUnlockedProgression
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(defaultUnlockedProgression, local13) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182046F55
        endif
		ProjectM.DefaultUnlockedProgressionAuthoring defaultUnlockedProgression2 = this.DefaultUnlockedProgression

		ProjectM.PrefabGuidComponent component = defaultUnlockedProgression2.GetComponent<ProjectM.PrefabGuidComponent>()
		ulong local18 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component, local18) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_182046F55
        endif
		ProjectM.DefaultUnlockedProgressionAuthoring defaultUnlockedProgression3 = this.DefaultUnlockedProgression

		ProjectM.PrefabGuidComponent component2 = defaultUnlockedProgression3.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component2.GuidHash

		System.Int32 int32 = .Add(guidHash) //(T elem)

		INSN_182046F55:

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> dynamicBuffer2 = .AddBuffer<ProjectM.UnlockedRecipeElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedShapeshiftElement> dynamicBuffer3 = .AddBuffer<ProjectM.UnlockedShapeshiftElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> dynamicBuffer4 = .AddBuffer<ProjectM.UnlockedBlueprintElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedPassiveElement> dynamicBuffer5 = .AddBuffer<ProjectM.UnlockedPassiveElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> dynamicBuffer6 = .AddBuffer<ProjectM.UnlockedAbilityElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> dynamicBuffer7 = .AddBuffer<ProjectM.Network.DiscoveredMapZoneElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedVBlood> dynamicBuffer8 = .AddBuffer<ProjectM.UnlockedVBlood>()

		System.Boolean boolean4 = .AddComponent<ProjectM.Attach>(entity) //(Entity entity)
		ProjectM.WorldType[] local33 = new ProjectM.WorldType[1]
		local33[0] = 2

		ProjectM.ConversionUtilities.StripComponentFromWorldsExcept<ProjectM.Attach>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionCollectionAuthoring
	System.Void .ctor()

		base..ctor()
		return



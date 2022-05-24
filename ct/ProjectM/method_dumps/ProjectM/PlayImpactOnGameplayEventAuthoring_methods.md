Type: PlayImpactOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayImpactOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.PlayImpactOnGameplayEvent>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.PlayImpactOnGameplayEvent> buffer = .GetBuffer<ProjectM.PlayImpactOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.PlayImpactOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.PlayImpactOnGameplayEvent>(entity) //(Entity entity)
		endif
        
		ProjectM.Sequencer.SequenceField primarySequence = this.PrimarySequence

		ProjectM.SequenceGUID sequenceGUID = primarySequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.ImpactEffectsMappingAsset impactMapping = this.ImpactMapping

		ProjectM.PrefabGUID prefabGUID = impactMapping.PrefabGUID

		base.ConvertEventIds()

		if (impactMapping != 0)
            goto INSN_1825AFC23
        endif

		INSN_1825AFC23:

		if (this.RandomRotationOffset == False)
            goto INSN_1825AFC38
        endif

		INSN_1825AFC38:
		System.Single single = this.RotationOffsetEuler.z

		[instruction error - managed method being called is null]
		  = single.

		if (this.RandomRotationOffset == False)
            goto INSN_1825AFC77
        endif

		INSN_1825AFC77:
		System.Single single2 = this.RotationOffsetEuler.z
		ulong local23 = 0

		[instruction error - managed method being called is null]
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional
		  = single2.

		System.Int32 int32 = conditional.Convert(entity, local23) //(Entity entity, EntityManager entityManager)

		Unity.Entities.DynamicBuffer`1<ProjectM.PlayImpactOnGameplayEvent> buffer2 = conditional.GetBuffer<ProjectM.PlayImpactOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 int322 = conditional.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayImpactOnGameplayEventAuthoring
	System.Void .ctor()
		this.SequenceRotationSource = 3

		base..ctor()
		return



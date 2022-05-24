Type: Script_Blood_CrimsonBeam


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		ProjectM.DealDamageParameters dealDamageParameters = .Convert()

		ProjectM.HealUtility/DealHealingParameters dealHealingParameters = .Convert()
		ulong local18 = 0

		ProjectM.HealUtility/DealHealingParameters dealHealingParameters2 = .Convert()
		local15 = local20

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataServer>(entity, local18) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement>(entity) //(Entity entity)
		System.Single tickRateClient = this.TickRateClient

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataClient>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement> dynamicBuffer2 = .AddBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement>(entity) //(Entity entity)
		ProjectM.Sequencer.SequenceField[] allyHitSequences = this.AllyHitSequences
		System.Int32 length = allyHitSequences.Length

		if (local5 < length)
		    ProjectM.Sequencer.SequenceField sequenceField = allyHitSequences[local5]

		    ProjectM.SequenceGUID sequenceGUID = sequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		    System.Int32 int32 = .Add(this) //(T elem)
		    local5 += 1
		endif
        
		ProjectM.Sequencer.SequenceField[] nonAllyHitSequences = this.NonAllyHitSequences
		System.Int32 length2 = nonAllyHitSequences.Length

		if (local5 >= length2)
            goto INSN_180D3F4BD
        endif
		ProjectM.Sequencer.SequenceField sequenceField2 = nonAllyHitSequences[local5]

		ProjectM.SequenceGUID sequenceGUID2 = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Int32 int322 = .Add(this) //(T elem)
		local5 += 1

		INSN_180D3F4BD:
		ProjectM.Scripting.HitFilter hitFilter = this.HitFilter
		ProjectM.GameplayConditionGroupData_Editor_Parent targetFilterCondition = this.TargetFilterCondition
		System.Single single = this.BoxSize.z
		System.Single single2 = this.BoxOffset.z

		System.Int32 int323 = targetFilterCondition.Convert()

		System.Boolean boolean3 = targetFilterCondition.AddComponentData<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam
	System.Void .ctor()

		base..ctor()
		return



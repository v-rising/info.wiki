Type: AggroConsumerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroConsumerComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.AggroSettingsAsset aggroSettingsAsset = this.AggroSettingsAsset
		ulong local5 = 0

		if (aggroSettingsAsset != 0)
		    local7 = local6
		endif
        
		ulong local8 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local10 = 0
		  = aggroSettingsAsset.

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = aggroSettingsAsset.
		ProjectM.AggroSettingsAsset aggroSettingsAsset2 = this.AggroSettingsAsset

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()
		local19 = local16
		local19 = local17
		local6 = local7
		local13 = local15
		local19 = local18

		System.Boolean boolean = entity.AddComponentData<ProjectM.AggroConsumer>()
		ProjectM.AggroRangeAsset aggroRangeAsset = this.AggroRangeAsset
		ulong local25 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(aggroRangeAsset, local25) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180FAE8F6
        endif
		ProjectM.AggroRangeAsset aggroRangeAsset2 = this.AggroRangeAsset
		ProjectM.AggroRangeAsset/ConeData cone = aggroRangeAsset2.Cone
		System.Single radius = cone.Radius
		System.Single angle = cone.Angle
		ProjectM.AggroRangeAsset/CircleData circle = aggroRangeAsset2.Circle
		System.Single aggroValue = aggroRangeAsset2.AggroValue
		radius = local32
		radius = local33

		System.Boolean boolean3 = circle.AddComponentData<ProjectM.GainAggroByVicinity>()

		INSN_180FAE8F6:
		ProjectM.AlertRangeAsset alertRangeAsset = this.AlertRangeAsset
		ulong local38 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(alertRangeAsset, local38) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_180FAE9DA
        endif
		ProjectM.AlertRangeAsset alertRangeAsset2 = this.AlertRangeAsset
		ProjectM.AlertRangeAsset/ConeData cone2 = alertRangeAsset2.Cone
		System.Single radius2 = cone2.Radius
		System.Single angle2 = cone2.Angle
		ProjectM.AlertRangeAsset/CircleData circle2 = alertRangeAsset2.Circle
		System.Single alertValue = alertRangeAsset2.AlertValue
		radius2 = local47
		radius2 = local46

		System.Boolean boolean5 = circle2.AddComponentData<ProjectM.GainAlertByVicinity>()

		INSN_180FAE9DA:
		ProjectM.AggroSettingsAsset aggroSettingsAsset3 = this.AggroSettingsAsset

		if (aggroSettingsAsset3.GainAggroByAlert == local5)
            goto INSN_180FAEA10
        endif

		System.Boolean boolean6 = circle2.AddComponentData<ProjectM.GainAggroByAlert>()

		INSN_180FAEA10:

		System.Boolean boolean7 = .AddComponentData<ProjectM.GainAggroByAlert>()
		  = boolean7.

		System.Boolean boolean8 = .AddComponentData<ProjectM.GainAggroByAlert>()
		  = boolean8.

		System.Boolean boolean9 = .AddComponentData<ProjectM.GainAggroByAlert>()
		  = boolean9.

		System.Boolean boolean10 = .AddComponentData<ProjectM.GainAggroByAlert>()
		  = boolean10.

		System.Boolean boolean11 = .AddComponentData<ProjectM.AggroModifiers>()

		System.Boolean boolean12 = .AddComponentData<ProjectM.AlertModifiers>()

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> dynamicBuffer = .AddBuffer<ProjectM.AggroBuffer>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.AlertBuffer>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroCandidateBufferElement> dynamicBuffer3 = .AddBuffer<ProjectM.AggroCandidateBufferElement>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroDamageHistoryBufferElement> dynamicBuffer4 = .AddBuffer<ProjectM.AggroDamageHistoryBufferElement>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement> dynamicBuffer5 = .AddBuffer<ProjectM.ExternalAggroBufferElement>(entity) //(Entity entity)
		ProjectM.AggroSettingsAsset aggroSettingsAsset4 = this.AggroSettingsAsset

		System.Boolean boolean13 = .AddComponentData<ProjectM.AggroDamageHistoryConfig>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroConsumerComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AggroConsumer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroConsumerComponent
	System.Void .ctor()
		this.MaxDistanceFromPreCombatPositionOverride = -1

		base..ctor()
		return



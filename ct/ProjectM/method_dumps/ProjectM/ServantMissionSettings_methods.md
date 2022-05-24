Type: ServantMissionSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantMissionSettings
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.Int32 staticPartyBonus = this.StaticPartyBonus
		System.Single missionLootVariance = this.MissionLootVariance
		ProjectM.PrefabGuidComponent missionBuff = this.MissionBuff

		System.Int32 guidHash = missionBuff.GuidHash
		StunLocalization.LocalizationKey lKey_MissionStarted = this.LKey_MissionStarted
		StunLocalization.LocalizationKey lKey_MissionSuccess = this.LKey_MissionSuccess
		StunLocalization.LocalizationKey lKey_MissionFailed = this.LKey_MissionFailed

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting> dynamicBuffer = .AddBuffer<ProjectM.ServantMissionSetting>()
		System.Collections.Generic.List`1<ProjectM.ServantMissionSetting> missions = this.Missions

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 int32 = .Add(current) //(T elem)
		endif
        
		local4 += 1

		.Dispose()

		if (constant34 != 0)
            goto INSN_181E594A3
        endif

		if (local4 == 0)
            goto INSN_181E59309
        endif
		System.Int32 -1 = 4294967295

		INSN_181E59309:

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantInjuredChance> dynamicBuffer2 = .AddBuffer<ProjectM.ServantInjuredChance>()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		T current2 = enumerator2.current

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_181E593E6
        endif

		[instruction error - managed method being called is null]

		System.Int32 int322 = .Add()

		INSN_181E593E6:

		.Dispose()

		if (constant57 != 0)
            goto INSN_181E594B4
        endif

		System.Boolean boolean3 = .AddComponentData<ProjectM.ServantMissionSettingsSingleton>()
		return
		throw new System.NullReferenceException()

		INSN_181E594A3:
		throw new System.NullReferenceException()

		INSN_181E594B4:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantMissionSettings
	System.Void .ctor()

		base..ctor()
		return



Type: YieldEssenceOnDeathComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.YieldEssenceOnDeathComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		if (this.OverrideEssence != local5)
		    System.Int32 overrideStaticEssence = this.OverrideStaticEssence
		    System.Single essenceSplitAreaRadius = this.EssenceSplitAreaRadius
		    ProjectM.PrefabGuidComponent essenceItemType = this.EssenceItemType

		    System.Int32 guidHash = essenceItemType.GuidHash

		    System.Boolean boolean = .AddComponentData<ProjectM.YieldEssenceOnDeath>()
		    return
		endif
        

		System.Boolean boolean2 = base.TryGetComponent<ProjectM.UnitLevelComponent>(local4) //(T& component)

		if (boolean2 != False)
		    ProjectM.Essence_StatsSettings_Asset essenceAssetSettings = this.EssenceAssetSettings
		    System.Collections.Generic.List`1<ProjectM.Essence_StatsSettings_EditorData> statsEditorData = essenceAssetSettings.statsEditorData

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_184A74FFE
            endif
		      = local5.

		    if (boolean3 != this.EssenceStatsType)
                goto INSN_184A74F64
            endif
		    System.Single local18 =  / 100
		      = local5.
		      = boolean3.

		    System.Single single = .Evaluate(local18) //(Single time)
		    ulong local22 = 0

		    System.Single single2 = Unity.Mathematics.math.clamp(single, local22, 1) //(Single x, Single a, Single b)
		      = local5.

		    INSN_184A74FFE:

		    .Dispose()

		    if (local25 != 0)
                goto INSN_184A75056
            endif
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184A75056:



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldEssenceOnDeathComponent
	System.Void .ctor()
		this.EssenceSplitAreaRadius = 15

		base..ctor()
		return



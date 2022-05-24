Type: YieldXPOnDeathComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.YieldXPOnDeathComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0

		if (this.OverrideXP != local6)
		    System.Int32 overrideStaticXP = this.OverrideStaticXP
		    System.Single xPSplitAreaRadius = this.XPSplitAreaRadius

		    System.Boolean boolean = .AddComponentData<ProjectM.YieldXPOnDeath>()
		    return
		endif
        

		System.Boolean boolean2 = base.TryGetComponent<ProjectM.UnitLevelComponent>(local5) //(T& component)

		if (boolean2 != False)
		    ProjectM.XP_StatsSettings_Asset xPAssetSettings = this.XPAssetSettings
		    System.Collections.Generic.List`1<ProjectM.XP_StatsSettings_EditorData> statsEditorData = xPAssetSettings.statsEditorData

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_18272E57A
            endif
		      = local6.

		    if (boolean3 != this.XPStatsType)
                goto INSN_18272E4E0
            endif
		    System.Single local16 =  / 100
		      = local6.
		      = boolean3.

		    System.Single single = .Evaluate(local16) //(Single time)
		    ulong local20 = 0

		    System.Single single2 = Unity.Mathematics.math.clamp(single, local20, 1) //(Single x, Single a, Single b)
		      = local6.

		    INSN_18272E57A:

		    .Dispose()

		    if (local23 != 0)
                goto INSN_18272E5D2
            endif
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18272E5D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldXPOnDeathComponent
	System.Void .ctor()
		this.XPSplitAreaRadius = 15

		base..ctor()
		return



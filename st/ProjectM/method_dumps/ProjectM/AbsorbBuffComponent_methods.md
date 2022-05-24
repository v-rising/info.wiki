Type: AbsorbBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single absorbCap = this.AbsorbCap

		System.Boolean boolean = .AddComponentData<ProjectM.AbsorbBuff>()

		if (this.AbsorbCapMode == constant12)

		    System.Boolean boolean2 = .AddComponent<ProjectM.MultiplyAbsorbCapBySpellPower>(entity) //(Entity entity)
		endif
        

		if (this.MaxHealthIncreaseCap == False)
            goto INSN_18494871F
        endif

		System.Boolean boolean3 = .AddComponentData<ProjectM.IncreaseAbsorbCapByMaxHealth>()

		INSN_18494871F:

		if (this.StackIncreaseAbsorb == False)
            goto INSN_18494874B
        endif

		System.Boolean boolean4 = .AddComponentData<ProjectM.AbsorbStackModifier>()

		INSN_18494874B:

		if (this.IsSiegeWeaponBuff == False)
            goto INSN_184948768
        endif
		ulong local13 = 0

		System.Boolean boolean5 = .AddComponentData<ProjectM.SiegeWeaponAbsorbCapByServerSettings>(entity, local13) //(Entity entity, T componentData)

		INSN_184948768:

		if (this.StackIncreaseCap == False)
            goto INSN_184948794
        endif

		System.Boolean boolean6 = .AddComponentData<ProjectM.AbsorbCapStackModifier>(entity, local13) //(Entity entity, T componentData)

		INSN_184948794:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.AbsorbBuff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffComponent
	System.Void .ctor()
		this.StackIncreaseCapModifier = 1
		this.AbsorbCap = 50
		this.StackIncreaseAbsorbModifier = 1
		this.AbsorbModifier = 0.25

		base..ctor()
		return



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
            goto INSN_1822E3C4F
        endif

		System.Boolean boolean3 = .AddComponentData<ProjectM.IncreaseAbsorbCapByMaxHealth>()

		INSN_1822E3C4F:

		if (this.StackIncreaseAbsorb == False)
            goto INSN_1822E3C7B
        endif

		System.Boolean boolean4 = .AddComponentData<ProjectM.AbsorbStackModifier>()

		INSN_1822E3C7B:

		if (this.IsSiegeWeaponBuff == False)
            goto INSN_1822E3C98
        endif
		ulong local13 = 0

		System.Boolean boolean5 = .AddComponentData<ProjectM.SiegeWeaponAbsorbCapByServerSettings>(entity, local13) //(Entity entity, T componentData)

		INSN_1822E3C98:

		if (this.StackIncreaseCap == False)
            goto INSN_1822E3CC4
        endif

		System.Boolean boolean6 = .AddComponentData<ProjectM.AbsorbCapStackModifier>(entity, local13) //(Entity entity, T componentData)

		INSN_1822E3CC4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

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



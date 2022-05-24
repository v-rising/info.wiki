Type: DurabilityAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DurabilityAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Single overrideMaxDurability = this.OverrideMaxDurability

		System.Boolean boolean = base.TryGetComponent<ProjectM.EquippableComponent>(local5) //(T& component)

		if (boolean != False)
		      = local5.

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)

		        System.Boolean boolean3 = base.TryGetComponent<ProjectM.ArmorLevelSourceComponent>(local5) //(T& component)

		        if (boolean3 == False)

		            System.Boolean boolean4 = base.TryGetComponent<ProjectM.WeaponLevelSourceComponent>(local5) //(T& component)

		            if (boolean4 == False)

		                System.Boolean boolean5 = base.TryGetComponent<ProjectM.SpellLevelSourceComponent>(local5) //(T& component)

		                if (boolean5 == False)

		                    System.Boolean boolean6 = base.TryGetComponent<ProjectM.ItemLevelSourceComponent>(local5) //(T& component)

		                    if (boolean6 == False)
                                goto INSN_184A2D7FE
                            endif
		                else
		                else
		                else
		                endif
                        
		                  = local5.
		                ulong local15 = 0

		                if (local5 == 0)
                            goto INSN_184A2D7FE
                        endif
		                ProjectM.Item_DurabilitySettings_Asset durabilityAssetSettings = this.DurabilityAssetSettings
		                ulong local18 = 0

		                System.Boolean boolean7 = UnityEngine.Object.op_Inequality(durabilityAssetSettings, local18) //(Object x, Object y)

		                if (boolean7 == False)
                            goto INSN_184A2D7FE
                        endif
		                ProjectM.Item_DurabilitySettings_Asset durabilityAssetSettings2 = this.DurabilityAssetSettings
		                System.Collections.Generic.List`1<ProjectM.Item_DurabilitySettings_EditorData> statsEditorData = durabilityAssetSettings2.statsEditorData

		                System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean8 = .MoveNext()

		                if (boolean8 == False)
                            goto INSN_184A2D7A8
                        endif
		                  = local4.

		                if (constant50 != )
                            goto INSN_184A2D6F0
                        endif
		                System.Single local25 =  / 100
		                  = local4.
		                  = local5.

		                System.Single single = .Evaluate(local25) //(Single time)

		                System.Single single2 = Unity.Mathematics.math.clamp(single, local15, 1) //(Single x, Single a, Single b)
		                  = local4.
		                  = local4.
		                local5 -= constant50

		                INSN_184A2D7A8:

		                .Dispose()

		                if (local31 != 0)
                            goto INSN_184A2D965
                        endif
		            endif
                    

		            if (this.OverrideDurabilityFromStatsAsset == False)
                        goto INSN_184A2D80F
                    endif
		            System.Single overrideMaxDurability2 = this.OverrideMaxDurability

		            INSN_184A2D80F:
		            System.Boolean loseDurabilityOnDamageTaken = this.LoseDurabilityOnDamageTaken
		            System.Int64 local35 = 1
		            System.Boolean local36 = loseDurabilityOnDamageTaken != False

		            if (this.LoseDurabilityOnDamageDealt == False)
                        goto INSN_184A2D845
                    endif
		            System.Boolean local37 = loseDurabilityOnDamageTaken != False

		            INSN_184A2D845:

		            if (this.LoseDurabilityOnSpellUse == False)
                        goto INSN_184A2D852
                    endif

		            INSN_184A2D852:
		            System.Single takeDamageDurabilityLossFactor = this.TakeDamageDurabilityLossFactor
		            System.Single siegeDamageModifier = this.DealDamageTypeModifiers.SiegeDamageModifier
		            ProjectM.Sequencer.SequenceField repairSequence = this.RepairSequence

		            ProjectM.SequenceGUID sequenceGUID = repairSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		            System.Single factor_One_WeaponLevelBelow = this.Factor_One_WeaponLevelBelow
		            System.Single factor_Three_WeaponLevelsBelow = this.Factor_Three_WeaponLevelsBelow
		            ulong local47 = 0
		            factor_One_WeaponLevelBelow = local45

		            System.Boolean boolean9 = .AddComponentData<ProjectM.Shared.Durability>()
		            return
		            throw new System.NullReferenceException()

		            INSN_184A2D965:



	Generated Pseudocode:

	Declaring Type: ProjectM.DurabilityAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Shared.Durability>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DurabilityAuthoring
	System.Void .ctor()
		this.Factor_One_WeaponLevelBelow = 0.8
		this.Factor_Two_WeaponLevelsBelow = 0.6
		this.Factor_Three_WeaponLevelsBelow = 0.4

		base..ctor()
		return



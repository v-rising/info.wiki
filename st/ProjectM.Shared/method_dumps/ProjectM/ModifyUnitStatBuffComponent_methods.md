Type: ModifyUnitStatBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ModifyUnitStatBuff_DOTS> dynamicBuffer = .AddBuffer<ProjectM.ModifyUnitStatBuff_DOTS>()
		ulong local8 = 0
		ProjectM.ModifyUnitStatBuffComponent/ModifyUnitStatBuffArray modifications = this.Modifications

		System.Int32 length = modifications.Length

		if (local4 < length)
		    ProjectM.ModifyUnitStatBuffComponent/ModifyUnitStatBuffArray modifications2 = this.Modifications

		    T item = .Item

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)

		        System.Boolean boolean2 = base.TryGetComponent<ProjectM.ArmorLevelSourceComponent>(local4) //(T& component)

		        if (boolean2 == False)

		            System.Boolean boolean3 = base.TryGetComponent<ProjectM.WeaponLevelSourceComponent>(local4) //(T& component)

		            if (boolean3 == False)

		                System.Boolean boolean4 = base.TryGetComponent<ProjectM.SpellLevelSourceComponent>(local4) //(T& component)

		                if (boolean4 == False)

		                    System.Boolean boolean5 = base.TryGetComponent<ProjectM.ItemLevelSourceComponent>(local4) //(T& component)

		                    if (boolean5 == False)
                                goto INSN_181D2AC71
                            endif
		                else
		                else
		                else
		                endif
                        
		                  = local4.

		                INSN_181D2AC71:

		                System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean6 = .MoveNext()

		                if (boolean6 == False)
                            goto INSN_181D2AD4E
                        endif

		                if ( != constant59)
                            goto INSN_181D2ACC0
                        endif
		                  = local5.

		                System.Single single = .Evaluate(local8) //(Single time)

		                System.Single single2 = Unity.Mathematics.math.clamp(single, local8, 1) //(Single x, Single a, Single b)
		                  = local5.

		                INSN_181D2AD4E:
		                local4 += 1

		                .Dispose()

		                if (constant67 != 0)
                            goto INSN_181D2AE72
                        endif

		                if (local4 == 0)
                            goto INSN_181D2ADD0
                        endif
		                System.Int32 -1 = 4294967295
		            endif
                    
		            ulong local34 = 0

		            System.Int32 int32 = .Add()
		            local4 += 1
		        endif
                
		        return
		        throw new System.NullReferenceException()

		        INSN_181D2AE72:



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStatBuffComponent
	System.Void .ctor()

		base..ctor()
		return



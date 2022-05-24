Type: LocalizedStringBuilderBase


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedStringBuilderBase
	StunLocalization.LocalizedString Build(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local3 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizedKeyValue> list = new System.Collections.Generic.List`1<StunLocalization.LocalizedKeyValue>()

		list..ctor()

		System.Boolean boolean = list.HasComponent<ProjectM.UI.LocalizedStringBuilderParameter>()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UI.LocalizedStringBuilderParameter> buffer = .GetBuffer<ProjectM.UI.LocalizedStringBuilderParameter>()
		      = entityManager.
		      = entityManager.
		     += 

		    if ( < constant17)

		        System.Int32 length = .Length

		        if ( < length)

		            T item = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            if ( == length)

		                System.String string = .ToString()

		                System.String string2 = .ToString()

		                StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		                list.Add()
		                  = entityManager.
		                 += 1
		            endif
                    
		            ulong local21 = 0

		            StunLocalization.LocalizedKeyValue[] localizedKeyValueArray = list.ToArray()

		            System.Boolean boolean2 = ProjectM.AssetGuid.op_Inequality()

		            if (boolean2 == False)
                        goto INSN_180DB3117
                    endif
		            ulong local26 = 0
		            StunLocalization.LocalizedKeyValue[] local28 = new StunLocalization.LocalizedKeyValue[local26]

		            INSN_180DB3117:

		            if (localizedKeyValueArray == 0)
                        goto INSN_180DB3134
                    endif

		            ._SetValues(localizedKeyValueArray) //(LocalizedKeyValue[] values)

		            INSN_180DB3134:

		            if ( == 0)
                        goto INSN_180DB3147
                    endif

		            .RebuildText()

		            INSN_180DB3147:
		            this.Key = local21
		            this.ParameterIndex = local27
		            return this
		            throw new System.NullReferenceException()



Type: BaseBlock


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/BaseBlock
	System.Boolean get_HasVariants()
		System.Collections.Generic.List`1<ProjectM.Terrain.FullBlocksetDefinition/BaseBlockVariant> variants = this.Variants

		if (variants == 0)
		    return variants
		endif
        
		System.Boolean local2 =  > 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/BaseBlock
	ProjectM.Terrain.FullBlocksetDefinition/BaseBlockVariant GetRandomVariant()
		. = 18446744073709551614
		ulong local1 = 0

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo.Length > local1)
		        ulong local3 = 0

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		        T current = enumerator.current
		          = enumerator.

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)

		            System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		            if (boolean2 != False)
		            endif
                    
		            local1 += 1
		            ulong local13 = 0

		            .Dispose()

		            if (constant28 != 0)
                        goto INSN_1811E5ABF
                    endif

		            if (local1 == 0)
                        goto INSN_1811E58F7
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1811E58F7:

		            if ( == 93)
                        goto INSN_1811E5A68
                    endif

		            System.Single single = UnityEngine.Random.Range(local13, local3) //(Single minInclusive, Single maxInclusive)
		            ulong local16 = 0

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		            T current2 = enumerator2.current
		              = enumerator2.

		            System.Boolean boolean3 = .MoveNext()

		            if (boolean3 == False)
                        goto INSN_1811E5A26
                    endif

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		            if (boolean4 == False)
                        goto INSN_1811E5974
                    endif

		            if (boolean4 == False)
                        goto INSN_1811E5974
                    endif

		            INSN_1811E5A26:

		            .Dispose()

		            if (constant52 != 0)
                        goto INSN_1811E5ACA
                    endif
		        else
		            ulong local27 = 0
		        endif
                
		        this.BaseBlockType = local27
		        this. = local27
		        return this

		        INSN_1811E5ABF:

		        INSN_1811E5ACA:



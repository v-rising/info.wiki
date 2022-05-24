Type: CollectLocalPositionNormalTangentForEachMeshJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker/CollectLocalPositionNormalTangentForEachMeshJob
	System.Void Execute(System.Int32 rmindex)
		System.Int64 local2 = rmindex * 136

		if ( > 1)

		    if (rmindex > 0)

		        if ( <= 32)
		            Unity.Collections.NativeArray`1<Unity.Mathematics.float3> transformSclList = this.transformSclList
		            Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> transformRotList = this.transformRotList
		            rmindex += rmindex
		            ulong local6 = 0
		            ulong local7 = 0

		            System.Single single = Unity.Mathematics.math.length()

		            if ( > local6)
		            else
		            endif
                    

		            if (local6 <= )
                        goto INSN_1844CFA58
                    endif

		            INSN_1844CFA58:

		            if ( <= local6)
                        goto INSN_1844CFA6F
                    endif

		            INSN_1844CFA6F:

		            if (local6 > )
                        goto INSN_1844CFA7B
                    endif

		            INSN_1844CFA7B:
		            ulong local15 = 0

		            if (local7 <= 0)
                        goto INSN_1844CFB9E
                    endif
		            transformSclList += local15
		            System.Void* local17 = transformSclList.m_Buffer

		            if ( == 0xFFFF0000)
                        goto INSN_1844CFB8C
                    endif

		            MagicaCloth.RenderMeshWorker.CollectionVertex()

		            INSN_1844CFB8C:
		            local15 += 1

		            INSN_1844CFB9E:
		        endif
                
		        return



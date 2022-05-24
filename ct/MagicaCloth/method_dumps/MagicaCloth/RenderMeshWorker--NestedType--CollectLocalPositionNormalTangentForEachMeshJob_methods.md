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
                        goto INSN_185E01EB8
                    endif

		            INSN_185E01EB8:

		            if ( <= local6)
                        goto INSN_185E01ECF
                    endif

		            INSN_185E01ECF:

		            if (local6 > )
                        goto INSN_185E01EDB
                    endif

		            INSN_185E01EDB:
		            ulong local15 = 0

		            if (local7 <= 0)
                        goto INSN_185E01FFE
                    endif
		            transformSclList += local15
		            System.Void* local17 = transformSclList.m_Buffer

		            if ( == 0xFFFF0000)
                        goto INSN_185E01FEC
                    endif

		            MagicaCloth.RenderMeshWorker.CollectionVertex()

		            INSN_185E01FEC:
		            local15 += 1

		            INSN_185E01FFE:
		        endif
                
		        return



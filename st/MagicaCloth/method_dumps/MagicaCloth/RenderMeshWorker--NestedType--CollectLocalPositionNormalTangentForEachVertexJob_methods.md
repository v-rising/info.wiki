Type: CollectLocalPositionNormalTangentForEachVertexJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker/CollectLocalPositionNormalTangentForEachVertexJob
	System.Void Execute(System.Int32 vindex)
		Unity.Collections.NativeArray`1<System.UInt32> renderVertexFlagList = this.renderVertexFlagList

		if ( != 0xFFFF0000)
		    ulong local3 = 0

		    [instruction error - managed method being called is null]
		    System.Int64 local4 = renderVertexFlagList * 136

		    if (this > 1)

		        if (renderVertexFlagList > 0)

		            if (this <= 32)
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> transformPosList = this.transformPosList
		                Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> transformRotList = this.transformRotList
		                System.Int32 0 = 0
		                local3 += local3
		                ulong local8 = 0

		                System.Single single = Unity.Mathematics.math.length()

		                if ( > local8)
		                else
		                endif
                        

		                if (local8 <= )
                            goto INSN_1844CFE80
                        endif

		                INSN_1844CFE80:

		                if ( <= local8)
                            goto INSN_1844CFE97
                        endif

		                INSN_1844CFE97:

		                if (local8 > )
                            goto INSN_1844CFEA3
                        endif

		                INSN_1844CFEA3:
		                vindex -= transformPosList

		                MagicaCloth.RenderMeshWorker.CollectionVertex()
		            endif
                    
		            return



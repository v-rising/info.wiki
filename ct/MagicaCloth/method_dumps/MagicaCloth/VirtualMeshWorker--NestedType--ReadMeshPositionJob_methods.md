Type: ReadMeshPositionJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker/ReadMeshPositionJob
	System.Void Execute(System.Int32 vindex)
		Unity.Collections.NativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList

		if (constant5 != 0)
		    System.Int64 local4 = quaternion * 68

		    if (quaternion > 1)

		        if (constant7 > 0)

		            if (quaternion <= 32)
		                ulong local6 = 0
		                 += quaternion
		                ulong local11 = 0
		                 -= local7
		                 += vindex
		                ulong local13 = 0

		                System.Int32 int32 = MagicaCloth.DataUtility.Unpack4_28Hi()
		                ulong local17 = 0
		                vindex = int32

		                System.Int32 int322 = MagicaCloth.DataUtility.Unpack4_28Low()

		                if (vindex > 0)
		                    int322 += quaternion
		                    System.Int64 local19 = int322 * 44
		                    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> transformRotList = this.transformRotList
		                    il2cppMethodInfo += il2cppMethodInfo
		                    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> transformPosList = this.transformPosList

		                    [instruction error - managed method being called is null]
		                    System.Int32 m_Length = transformPosList.m_Length
		                      = local13 * .

		                    [instruction error - managed method being called is null]
		                      = m_Length.

		                    if (local6 <= )

		                        if (local6 <= local11)

		                            if (local6 <= )

		                                [instruction error - managed method being called is null]
		                                  = m_Length.

		                                [instruction error - managed method being called is null]
		                                  = m_Length.

		                                [instruction error - managed method being called is null]
		                                  = m_Length.

		                                [instruction error - managed method being called is null]
		                                  = m_Length.
		                            else

		                                [instruction error - managed method being called is null]
		                                  = m_Length.

		                                [instruction error - managed method being called is null]
		                                  = m_Length.

		                                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                                if ( > local6)
		                                else
		                                endif
                                        

		                                if (local6 <= )
                                            goto INSN_185E03594
                                        endif

		                                INSN_185E03594:

		                                if (local11 <= local6)
                                            goto INSN_185E035A8
                                        endif

		                                INSN_185E035A8:

		                                if (local6 <= local11)
                                            goto INSN_185E035B8
                                        endif

		                                INSN_185E035B8:

		                                if ( <= local6)
                                            goto INSN_185E035CC
                                        endif

		                                INSN_185E035CC:

		                                if (local6 <= )
                                            goto INSN_185E035DC
                                        endif

		                                INSN_185E035DC:
		                                  = local6 * .
		                                  = local6 * .
		                                  = local6 * .

		                                [instruction error - managed method being called is null]
		                                  = quaternion.

		                                [instruction error - managed method being called is null]
		                                  = quaternion.

		                                [instruction error - managed method being called is null]
		                                  = quaternion.

		                                [instruction error - managed method being called is null]
		                                  = quaternion.
		                            endif
                                    
		                            local19 += 44

		                            if (local6 == )
		                            endif
                                    
		                            Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList
		                             += vindex
		                            virtualPosList.m_Length = local17

		                            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.LookRotation()
		                            vindex += vindex
		                            Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList
		                            virtualRotList.m_Buffer = constant53
		                        endif
                                
		                        return



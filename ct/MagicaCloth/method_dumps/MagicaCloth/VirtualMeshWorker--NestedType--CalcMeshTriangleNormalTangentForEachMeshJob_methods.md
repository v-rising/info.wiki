Type: CalcMeshTriangleNormalTangentForEachMeshJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker/CalcMeshTriangleNormalTangentForEachMeshJob
	System.Void Execute(System.Int32 mindex)

		if (mindex != 0)
		    System.Int64 local2 = mindex * 68

		    if (quaternion > 1)

		        if (quaternion > 0)

		            if (quaternion <= 32)
		                 += quaternion

		                if (quaternion > 0)
		                    Unity.Collections.NativeArray`1<System.Int32> sharedTriangles = this.sharedTriangles
		                    Unity.Collections.NativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList
		                    System.Void* local8 = sharedTriangles.m_Buffer

		                    if (constant17 != 0)
		                        System.Void* local9 = sharedTriangles.m_Buffer

		                        if (constant19 != 0)
		                            System.Void* local10 = sharedTriangles.m_Buffer

		                            if (constant21 != 0)

		                                Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		                                System.Single single = float3.z
		                                System.Void* local16 = virtualVertexUseList.m_Buffer
		                                System.Void* local17 = virtualVertexUseList.m_Buffer
		                                System.Single local18 = float3.x
		                                ulong local19 = 0

		                                if (constant21 != 0)
		                                      =  * .
		                                      =  * .
		                                endif
                                        
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualTriangleNormalList = this.virtualTriangleNormalList
		                                virtualTriangleNormalList.m_Length = single
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualTriangleTangentList = this.virtualTriangleTangentList
		                                virtualTriangleTangentList.m_Length = local18
		                            endif
                                    
		                            mindex += 12
		                             += 12
		                        endif
                                
		                        ulong local22 = 0
		                         -= quaternion
		                         += quaternion

		                        System.Int32 int32 = MagicaCloth.DataUtility.Unpack8_24Hi(mindex) //(UInt32 pack)
		                        ulong local28 = 0

		                        [instruction error - managed method being called is null]

		                        if (int32 == 0)
                                    goto INSN_185E00CD5
                                endif

		                        if (int32 <= 0)
                                    goto INSN_185E00B77
                                endif
		                        int32 += mindex
		                        mindex = int32
		                        local28 += 4
		                         += 

		                        if (int32 != 0)
                                    goto INSN_185E00AC3
                                endif

		                        INSN_185E00B77:

		                        Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		                        System.Single single2 = float32.z

		                        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		                        Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList
		                        virtualRotList.m_Buffer = constant62
		                        local22 += 1
		                         += 1
		                         += 4
		                         += 16

		                        INSN_185E00CD5:
		                    endif
                            
		                    return



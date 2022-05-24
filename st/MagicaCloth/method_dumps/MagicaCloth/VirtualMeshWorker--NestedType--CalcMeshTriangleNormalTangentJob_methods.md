Type: CalcMeshTriangleNormalTangentJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker/CalcMeshTriangleNormalTangentJob
	System.Void Execute(System.Int32 tindex)
		Unity.Collections.NativeArray`1<System.UInt16> virtualTriangleMeshIndexList = this.virtualTriangleMeshIndexList

		if (this != 0)
		    System.Int64 local3 = this * 68

		    if (this > 1)

		        if ( > 0)

		            if (constant6 > 0)

		                if (this <= 32)
		                    Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList
		                    this += this
		                    tindex -= sharedVirtualMeshInfoList
		                    tindex += sharedVirtualMeshInfoList
		                    Unity.Collections.NativeArray`1<System.Int32> sharedTriangles = this.sharedTriangles
		                    System.Void* local7 = sharedTriangles.m_Buffer

		                    if (constant9 != 0)
		                        System.Void* local8 = sharedTriangles.m_Buffer

		                        if (constant11 != 0)
		                            System.Void* local9 = sharedTriangles.m_Buffer

		                            if (constant13 != 0)

		                                Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		                                System.Single single = float3.z
		                                System.Single local15 = float3.x
		                                ulong local17 = 0

		                                if (constant13 != 0)
		                                endif
                                        
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> transformSclList = this.transformSclList

		                                if (local17 <= )
                                            goto INSN_1844CEE01
                                        endif

		                                INSN_1844CEE01:
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualTriangleNormalList = this.virtualTriangleNormalList
		                                virtualTriangleNormalList.m_Length = single
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualTriangleTangentList = this.virtualTriangleTangentList
		                                virtualTriangleTangentList.m_Length = local16
		                            endif
                                    
		                        endif
                                
		                    endif
                            
		                    return



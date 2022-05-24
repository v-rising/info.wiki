Type: CalcVertexNormalTangentFromTriangleJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker/CalcVertexNormalTangentFromTriangleJob
	System.Void Execute(System.Int32 vindex)
		Unity.Collections.NativeArray`1<System.Byte> virtualVertexFlagList = this.virtualVertexFlagList

		if (constant5 != 0)

		    if (constant7 != 0)
		        System.Int64 local5 = quaternion * 68

		        if (quaternion > 1)

		            if ( > 0)

		                if (constant13 > 0)

		                    if (quaternion <= 32)
		                        Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList
		                         += quaternion
		                        sharedVirtualMeshInfoList -= quaternion
		                        sharedVirtualMeshInfoList += vindex
		                        System.Void* local8 = sharedVirtualMeshInfoList.m_Buffer

		                        System.Int32 int32 = MagicaCloth.DataUtility.Unpack8_24Hi(vindex) //(UInt32 pack)

		                        [instruction error - managed method being called is null]

		                        if (int32 != 0)

		                            if (int32 > 0)
		                                int32 += int32
		                                int32 += 4
		                                 += 

		                                if (int32 == 0)
		                                endif
                                        

		                                Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		                                System.Single single = float3.z

		                                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		                                vindex += vindex
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList
		                                virtualRotList.m_Buffer = constant42
		                            endif
                                    
		                        endif
                                
		                        return



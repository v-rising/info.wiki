Type: ParticleToVertexJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker/ParticleToVertexJob
	System.Void Execute(System.Int32 index)
		ulong local2 = 0
		//UNKNOWN CLASS OFFSET READ HERE
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		System.Int64 local5 = quaternion * 68

		if (quaternion > 1)

		    if (virtualMeshInfoList > 0)

		        if (quaternion <= 32)

		            System.Boolean boolean = .TryGetFirstValue()

		            if (boolean != False)

		                if (constant18 > 2)
		                    Unity.Collections.NativeArray`1<System.Int32> teamIdList = this.teamIdList
		                    System.Int64 local14 = constant16 * 228
		                      = local14.
		                    local5. = constant21
		                      = local14.
		                    local5. = 
		                      = local14.
		                    local5. = constant21
		                      = local14.
		                    local5. = 
		                      = local14.
		                    local5. = constant21
		                      = local14.
		                    local5. = 
		                      = local14.
		                    local5. = constant21
		                    local5. = 
		                      = local14.
		                      = local14.
		                    local5.m_value = constant22
		                      = local14.
		                    local5. = 
		                      = local14.
		                    local5. = constant22
		                      = local14.
		                    local5. = 
		                      = local14.
		                    local5. = constant22
		                    local5. = 
		                    local5. = teamIdList
		                endif
                        
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> particlePosList = this.particlePosList
		                 += constant15
		                local2 += 1

		                System.Boolean boolean2 = .TryGetNextValue()

		                if (boolean2 == False)

		                    if (local2 > 0)

		                        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		                        System.Single single = float3.z

		                        Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		                        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList
		                        System.Single single2 = float32.z
		                        virtualPosList.m_Length = local2

		                        Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()
		                        System.Single single3 = float33.z
		                          =  * .
		                          =  * .
		                          =  * .
		                          = single * .
		                        ulong local31 = 0

		                        ..ctor()
		                        Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList
		                        index += index
		                        virtualRotList.m_Buffer = local31
		                    endif
                            
		                endif
                        
		            endif
                    
		            return



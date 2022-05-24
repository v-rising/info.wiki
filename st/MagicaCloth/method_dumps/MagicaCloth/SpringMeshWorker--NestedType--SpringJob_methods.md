Type: SpringJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker/SpringJob
	System.Void Execute(System.Int32 index)
		//UNKNOWN CLASS OFFSET READ HERE
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		System.Int64 local5 = TryGetNextValue * 68

		if (TryGetNextValue > 1)

		    if (virtualMeshInfoList > 0)

		        if (TryGetNextValue <= 32)
		            ulong local7 = 0
		            ulong local8 = 0

		            System.Boolean boolean = .TryGetFirstValue()

		            if (boolean != False)

		                System.Boolean isValid = .IsValid()

		                if (isValid != False)
		                endif
                        

		                System.Boolean boolean2 = .TryGetNextValue()

		                if (boolean2 == False)

		                    if (local8 > local7)

		                        System.Boolean boolean3 = .TryGetFirstValue()

		                        if (boolean3 != False)
		                            Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList
		                             += index

		                            System.Boolean isValid2 = .IsValid()

		                            if (isValid2 != False)
		                                 += 
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> particleBasePosList = this.particleBasePosList

		                                [instruction error - managed method being called is null]
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> particleRotList = this.particleRotList

		                                [instruction error - managed method being called is null]
		                                System.Int32 m_Length = particleRotList.m_Length
		                            endif
                                    

		                            System.Boolean boolean4 = .TryGetNextValue()

		                            if (boolean4 == False)
		                                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualPosList2 = this.virtualPosList
		                                virtualPosList2.m_Length = local17
		                            endif
                                    
		                        endif
                                
		                        return



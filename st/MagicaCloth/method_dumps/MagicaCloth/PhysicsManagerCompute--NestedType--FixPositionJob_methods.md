Type: FixPositionJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerCompute/FixPositionJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList > 1)
		    Unity.Collections.NativeArray`1<System.Int32> teamIdList = this.teamIdList
		    System.Int64 local5 =  * 228
		      = local5.
		    index. = constant3
		      = local5.
		    index. = 
		      = local5.
		    index. = constant3
		      = local5.
		    index. = 
		      = local5.
		    index. = constant3
		      = local5.
		    index. = 
		    index. = constant3
		      = local5.
		    index. = constant3
		      = local5.
		      = local5.
		    index.m_value = constant4
		      = local5.
		    index. = constant3
		      = local5.
		    index. = constant4
		      = local5.
		    index. = constant3
		      = local5.
		    index. = constant4
		    index. = constant3
		    index. = teamIdList

		    if (this.runCount < teamIdList)

		        if (flagList <= 6)
		            index += index
		            ulong local7 = 0

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.normalize()
		            Unity.Collections.NativeArray`1<Unity.Mathematics.float3> collisionNormalList = this.collisionNormalList
		            Unity.Collections.NativeArray`1<Unity.Mathematics.float3> posList = this.posList
		            Unity.Collections.NativeArray`1<System.Single> frictionList = this.frictionList
		              = frictionList * .
		            Unity.Collections.NativeArray`1<System.Single> staticFrictionList = this.staticFrictionList
		            ulong local16 = 0

		            if (local7 != 0)

		                if ( > local16)

		                    System.Single single = Unity.Mathematics.math.length()
		                      =  * .

		                    if (constant4 <= single)
		                        System.Single local21 = single / 0.2

		                        System.Single single2 = Unity.Mathematics.math.max(local21, 0.05000000074505806) //(Single x, Single y)
		                        System.Single local23 = single2 * this.updatePower
		                    else
		                        System.Single local24 =  * 0.02
		                    endif
                            
		                    single = local24

		                    System.Single single3 = Unity.Mathematics.math.saturate(single) //(Single x)
		                else
		                    System.Single local29 =  * 0.05

		                    System.Single single4 = Unity.Mathematics.math.saturate(local29) //(Single x)
		                endif
                        
		                ulong local33 = 0
		                if ( > constant22) System.Void* local34 = collisionNormalList.m_Buffer

		                if (local34 == 0)
                            goto INSN_18207E81D
                        endif
		                  =  * .
		                  =  * .
		                  =  * .
		                System.Single local38 =  * 1.5
		                System.Single local39 =  * 0.5

		                System.Single single5 = Unity.Mathematics.math.saturate(local38) //(Single x)

		                INSN_18207E81D:
		                 += 

		                System.Single single6 = .Evaluate()
		                local39 = single6
		                  = local39 * .
		                ulong local46 = 0

		                Unity.Mathematics.float3 float3 = MagicaCloth.MathUtility.ClampVector()
		                System.Single single7 = float3.z

		                Unity.Mathematics.float3 float32 = MagicaCloth.MathUtility.ClampVector()
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList
		                System.Single single8 = float32.z
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> velocityList = this.velocityList
		                localPosList.m_Length = single8
		                velocityList.m_Length = single7
		                Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList
		                oldPosList.m_Length = 
		                Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList
		                oldRotList.m_Buffer = 0
		            endif
                    
		        endif
                
		        return



Type: CollisionExtrusionJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderExtrusionConstraint/CollisionExtrusionJob
	System.Void Execute(System.Int32 index)

		if ( > 1)

		    if ( <= 6)

		        if ( <= 16)
		            Unity.Collections.NativeArray`1<System.Int32> teamIdList = this.teamIdList
		            System.Int64 local4 = this * 228
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.
		              = local4.

		            if (teamIdList > 1)

		                if (teamIdList > 32)

		                    if (constant10 < teamIdList)
		                        Unity.Collections.NativeArray`1<System.Int32> collisionLinkIdList = this.collisionLinkIdList

		                        if (local4 > constant11)

		                            if (collisionLinkIdList > 1)

		                                if (collisionLinkIdList > 16)
		                                    Unity.Collections.NativeArray`1<System.Single> frictionList = this.frictionList
		                                    local4 += local4
		                                    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> posList = this.posList

		                                    [instruction error - managed method being called is null]
		                                    System.Int32 m_Length = posList.m_Length
		                                    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> nextRotList = this.nextRotList

		                                    [instruction error - managed method being called is null]
		                                    System.Int32 m_Length2 = nextRotList.m_Length

		                                    System.Single single = Unity.Mathematics.math.length()
		                                    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> collisionNormalList = this.collisionNormalList
		                                      = local17 * .

		                                    System.Single single2 = Unity.Mathematics.math.max()

		                                    System.Single single3 = Unity.Mathematics.math.saturate(single2) //(Single x)
		                                    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> nextPosList = this.nextPosList
		                                    nextPosList.m_Length = frictionList
		                                    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> posList2 = this.posList
		                                    posList2.m_Length = frictionList
		                                endif
                                        
		                            endif
                                    
		                            return



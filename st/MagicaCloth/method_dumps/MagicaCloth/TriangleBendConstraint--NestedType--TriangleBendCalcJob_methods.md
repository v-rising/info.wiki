Type: TriangleBendCalcJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleBendConstraint/TriangleBendCalcJob
	System.Void Execute(System.Int32 index)

		if ( > 0)

		    if ( > 0)
		        Unity.Collections.NativeArray`1<MagicaCloth.TriangleBendConstraint/TriangleBendGroupData> triangleBendGroupDataList = this.triangleBendGroupDataList
		        System.Int64 local5 = index * 88

		        if (index != 0)

		            if (triangleBendGroupDataList != 0)
		                System.Int64 local6 = index * 228
		                  = local6.
		                index. = constant7
		                  = local6.
		                index. = 
		                  = local6.
		                index. = constant7
		                  = local6.
		                index. = 
		                  = local6.
		                index. = constant7
		                  = local6.
		                index. = 
		                index. = constant7
		                  = local6.
		                index. = constant7
		                  = index.
		                index.m_value = constant8
		                  = index.
		                index. = constant7
		                  = index.
		                index. = constant8
		                  = index.
		                index. = constant7
		                  = index.
		                  = index.
		                index. = constant8
		                index. = constant7
		                index. = index

		                if ( > 1)

		                    if (this.runCount < index)
		                          = local6.
		                        index.m_value = constant10
		                          = local6.
		                        index. = constant8
		                          = local6.
		                        index. = constant10
		                          = local6.
		                        index. = constant8
		                          = local6.
		                        index. = constant10
		                          = local6.
		                        index. = constant8
		                          = local6.
		                        index. = constant10
		                          = local6.
		                        index. = constant8
		                          = local6.
		                        index.m_value = constant11
		                          = local6.
		                        index. = constant8
		                          = local6.
		                        index. = constant11
		                          = local6.
		                        index. = constant8
		                          = local6.
		                        index. = constant11
		                        index. = constant8
		                        index. = index
		                        index += il2cppMethodInfo
		                        index += il2cppMethodInfo

		                        System.Single single = index.Evaluate()
		                        ulong local20 = 0

		                        System.Single single2 = Unity.Mathematics.math.length()

		                        if (single2 > 9.999999974752427E-07)
		                            ulong local23 = 0
		                              =  * .
		                              =  * .
		                              =  * .
		                              =  * .
		                              =  * .
		                              =  * .
		                              =  * .

		                            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize(local23) //(float3 x)

		                            Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize(local23) //(float3 x)
		                            System.Single single3 = float32.z
		                              =  * .
		                              = single3 * .

		                            System.Single single4 = Unity.Mathematics.math.clamp()
		                              = single2 * .
		                              =  * .
		                              =  * .
		                            ulong local50 = 0
		                              =  * .
		                              = local24 * .
		                              = local28 * .
		                              = local28 * .
		                              = local28 * .
		                            ulong local51 = 0
		                              = local24 * .
		                              = local28 * .
		                              =  * .
		                              =  * .
		                              = local24 * .
		                              = local51 * .
		                              = local28 * .
		                              =  * .

		                            if (local24 > local50)
		                            else
		                            endif
                                    
		                              = local51 * .
		                              = local51 * .
		                              = local51 * .
		                        endif
                                
		                        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer
		                        index += local20
		                        writeBuffer.m_Length = local7
		                        index += local20
		                        index += local20
		                        writeBuffer.m_Length = local8



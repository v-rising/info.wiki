Type: PolygonUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PolygonUtilities
	static System.Boolean IsInPolygon(Unity.Mathematics.float2 point, Unity.Collections.NativeArray`1<Unity.Mathematics.float2> polygon)
		System.Int32 m_Length = polygon.m_Length
		ulong local3 = 0

		if (m_Length > 0)
		    ulong local4 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (m_Length == 0)

		        if (m_Length == 0)
                    goto INSN_182BC636A
                endif
		    endif
            

		    if (m_Length != 0)
                goto INSN_182BC630F
            endif

		    if (m_Length != 0)
                goto INSN_182BC630F
            endif

		    if ( >= point)
                goto INSN_182BC636A
            endif

		    INSN_182BC630F:

		    if (constant4 <= )
                goto INSN_182BC6319
            endif

		    if ( >= constant4)
                goto INSN_182BC6323
            endif

		    INSN_182BC6319:

		    if (constant4 <= )
                goto INSN_182BC634A
            endif

		    INSN_182BC6323:
		    System.Boolean local5 = local3 == 0

		    INSN_182BC634A:
		    local4 += 1
		     += 8
		endif
        
		return local3

		INSN_182BC636A:
		System.Int64 local6 = 1
		return local6
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PolygonUtilities
	static System.Single DistanceToPolygon(Unity.Mathematics.float2 point, Unity.Collections.NativeArray`1<Unity.Mathematics.float2> polygon)
		ulong local2 = 0
		ulong local4 = 0

		if (il2cppMethodInfo > 0)
		      = .

		    if (il2cppMethodInfo == 0)

		        if (il2cppMethodInfo == 0)
                    goto INSN_182BC5EE1
                endif
		    endif
            

		    if (il2cppMethodInfo != 0)
                goto INSN_182BC5E92
            endif

		    if (il2cppMethodInfo != 0)
                goto INSN_182BC5E92
            endif

		    if (constant4 >= )
                goto INSN_182BC5EE1
            endif

		    INSN_182BC5E92:

		    if ( <= )
                goto INSN_182BC5E9C
            endif

		    if ( >= )
                goto INSN_182BC5EA6
            endif

		    INSN_182BC5E9C:

		    if ( <= )
                goto INSN_182BC5ECC
            endif

		    INSN_182BC5EA6:
		    System.Boolean local5 = local4 == 0

		    INSN_182BC5ECC:
		    local2 += 1

		    if (local5 == False)
                goto INSN_182BC5EE9
            endif

		    INSN_182BC5EE1:
		else
		    System.Int32 m_Length = polygon.m_Length

		    if (m_Length > 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        Unity.Mathematics.float2 closestPointOnLine = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()
		        ulong local10 = 0

		        [instruction error - managed method being called is null]

		        if (Math == 0)
		        endif
                
		         += 8
		    endif
            
		endif
        
		return constant8



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PolygonUtilities
	static System.Boolean IsInPolygon(Unity.Mathematics.float2 point, UnityEngine.Vector3[] polygon)
		System.Int32 length = polygon.Length
		ulong local3 = 0
		System.Int32 local4 = length - 1
		ulong local5 = 0

		if (local5 < length)
		    System.Int32 0 = 0

		    if (local5 == length)

		        if (local5 == length)
                    goto INSN_182BC623F
                endif
		    endif
            

		    if (local5 != length)
                goto INSN_182BC61EF
            endif

		    if (local5 != length)
                goto INSN_182BC61EF
            endif

		    if (constant7 >= point)
                goto INSN_182BC623F
            endif

		    INSN_182BC61EF:

		    if (constant3 <= )
                goto INSN_182BC61F9
            endif

		    if (constant4 >= constant3)
                goto INSN_182BC6203
            endif

		    INSN_182BC61F9:

		    if (constant3 <= constant4)
                goto INSN_182BC622A
            endif

		    INSN_182BC6203:
		    System.Boolean local6 = local3 == 0

		    INSN_182BC622A:
		    local5 += 1

		    INSN_182BC623F:
		    return True
		endif
        
		return local3
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PolygonUtilities
	static System.Boolean IsConvexPolygon(Unity.Collections.NativeArray`1<Unity.Mathematics.float2> polygon)
		System.Int32 m_Length = polygon.m_Length

		if (m_Length > 0)
		    ulong local2 = 0
		    ulong local3 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (m_Length == 0)
                goto INSN_182BC612A
            endif

		    if (1 != null)
                goto INSN_182BC612A
            endif
		     += 1
		    local2 += 1
		endif
        
		return True

		INSN_182BC612A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PolygonUtilities
	static System.Single CrossProductLength(Unity.Mathematics.float2 a, Unity.Mathematics.float2 b, Unity.Mathematics.float2 c)
		return 



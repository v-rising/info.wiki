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
                    goto INSN_1811FC41A
                endif
		    endif
            

		    if (m_Length != 0)
                goto INSN_1811FC3BF
            endif

		    if (m_Length != 0)
                goto INSN_1811FC3BF
            endif

		    if ( >= point)
                goto INSN_1811FC41A
            endif

		    INSN_1811FC3BF:

		    if (constant4 <= )
                goto INSN_1811FC3C9
            endif

		    if ( >= constant4)
                goto INSN_1811FC3D3
            endif

		    INSN_1811FC3C9:

		    if (constant4 <= )
                goto INSN_1811FC3FA
            endif

		    INSN_1811FC3D3:
		    System.Boolean local5 = local3 == 0

		    INSN_1811FC3FA:
		    local4 += 1
		     += 8
		endif
        
		return local3

		INSN_1811FC41A:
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
                    goto INSN_1811FBF91
                endif
		    endif
            

		    if (il2cppMethodInfo != 0)
                goto INSN_1811FBF42
            endif

		    if (il2cppMethodInfo != 0)
                goto INSN_1811FBF42
            endif

		    if (constant4 >= )
                goto INSN_1811FBF91
            endif

		    INSN_1811FBF42:

		    if ( <= )
                goto INSN_1811FBF4C
            endif

		    if ( >= )
                goto INSN_1811FBF56
            endif

		    INSN_1811FBF4C:

		    if ( <= )
                goto INSN_1811FBF7C
            endif

		    INSN_1811FBF56:
		    System.Boolean local5 = local4 == 0

		    INSN_1811FBF7C:
		    local2 += 1

		    if (local5 == False)
                goto INSN_1811FBF99
            endif

		    INSN_1811FBF91:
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
                    goto INSN_1811FC2EF
                endif
		    endif
            

		    if (local5 != length)
                goto INSN_1811FC29F
            endif

		    if (local5 != length)
                goto INSN_1811FC29F
            endif

		    if (constant7 >= point)
                goto INSN_1811FC2EF
            endif

		    INSN_1811FC29F:

		    if (constant3 <= )
                goto INSN_1811FC2A9
            endif

		    if (constant4 >= constant3)
                goto INSN_1811FC2B3
            endif

		    INSN_1811FC2A9:

		    if (constant3 <= constant4)
                goto INSN_1811FC2DA
            endif

		    INSN_1811FC2B3:
		    System.Boolean local6 = local3 == 0

		    INSN_1811FC2DA:
		    local5 += 1

		    INSN_1811FC2EF:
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
                goto INSN_1811FC1DA
            endif

		    if (1 != null)
                goto INSN_1811FC1DA
            endif
		     += 1
		    local2 += 1
		endif
        
		return True

		INSN_1811FC1DA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PolygonUtilities
	static System.Single CrossProductLength(Unity.Mathematics.float2 a, Unity.Mathematics.float2 b, Unity.Mathematics.float2 c)
		return 



Type: UserBitMask128


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static ProjectM.Network.UserBitMask128 get_None()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	System.Boolean get_IsEmpty()

		if (constant1 == 0)

		    if ( == constant3)

		        if ( == 0)
		            System.Boolean local2 =  == constant5
		            return local2
		        endif
                
		        ulong local3 = 0
		        return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	System.Void SetUserBit(System.Int32 userIndex)

		Unity.Assertions.Assert.IsTrue(userIndex) //(Boolean condition)
		System.Boolean local3 = userIndex < 128

		Unity.Assertions.Assert.IsTrue(local3) //(Boolean condition)
		  = this.
		this. = 
		return
		return
		return
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	System.Void RemoveUserBit(System.Int32 userIndex)

		Unity.Assertions.Assert.IsTrue(userIndex) //(Boolean condition)
		System.Boolean local3 = userIndex < 128

		Unity.Assertions.Assert.IsTrue(local3) //(Boolean condition)
		  = this.
		this. = 
		return
		return
		return
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static ProjectM.Network.UserBitMask128 op_BitwiseAnd(ProjectM.Network.UserBitMask128 left, ProjectM.Network.UserBitMask128 right)
		left.Value = local2
		return left



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static ProjectM.Network.UserBitMask128 op_BitwiseOr(ProjectM.Network.UserBitMask128 left, ProjectM.Network.UserBitMask128 right)
		left.Value = local2
		return left



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static ProjectM.Network.UserBitMask128 op_OnesComplement(ProjectM.Network.UserBitMask128 value)
		value.Value = local1
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static System.Void BitwiseAndIntoAInverted(Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> a, Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> b)
		System.Int32 m_Length = a.m_Length
		System.Boolean local3 = m_Length == 

		Unity.Assertions.Assert.IsTrue(local3) //(Boolean condition)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.UserBitMask128>()

		System.Void* unsafePtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.UserBitMask128>()

		if (constant10 > 0)
		    unsafePtr2 -= unsafePtr

		    if (constant10 == 0)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static System.Void BitwiseAndIntoA(Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> a, Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> b)
		System.Int32 m_Length = a.m_Length
		System.Boolean local3 = m_Length == 

		Unity.Assertions.Assert.IsTrue(local3) //(Boolean condition)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.UserBitMask128>()

		System.Void* unsafePtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.UserBitMask128>()

		if (constant10 > 0)
		    unsafePtr2 -= unsafePtr

		    if (constant10 == 0)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static System.Boolean AnySet(Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> a)

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<ProjectM.Network.UserBitMask128>()
		System.Int32 m_Length = a.m_Length

		if (m_Length > 0)
		    ulong local4 = 0

		    while (constant8 == 0)
		        local4 += 1
		    endwhile
            
		    goto INSN_180FE7FD6
            
		    ulong local5 = 0
		    return local5

		    INSN_180FE7FD6:
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	System.Void GetUsers(Unity.Collections.NativeList`1<System.Int32> users)

		ProjectM.Network.UserBitMask128.GetUsers()
		  = this.
		System.Int32 32 = 32

		ProjectM.Network.UserBitMask128.GetUsers()
		  = this.
		System.Int32 64 = 64

		ProjectM.Network.UserBitMask128.GetUsers()
		  = this.
		System.Int32 96 = 96

		ProjectM.Network.UserBitMask128.GetUsers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	System.Void GetUsers(Unity.Collections.NativeList`1<System.Byte> users)

		ProjectM.Network.UserBitMask128.GetUsers()
		  = this.
		System.Int32 32 = 32

		ProjectM.Network.UserBitMask128.GetUsers()
		  = this.
		System.Int32 64 = 64

		ProjectM.Network.UserBitMask128.GetUsers()
		  = this.
		System.Int32 96 = 96

		ProjectM.Network.UserBitMask128.GetUsers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static System.Void GetUsers(System.Int32 bitset, System.Int32 userOffset, Unity.Collections.NativeList`1<System.Int32> users)

		if (bitset != 0)
		    System.Int64 local3 = 0x4330000000000000

		    if (bitset != 0)
		        bitset += local3
		    else
		        System.Int64 local4 = 32
		    endif
            
		    local4 += userOffset

		    users.Add()
		    System.Int32 local5 = bitset - 1

		    while (bitset == 0)
		    endwhile
            
		    goto INSN_180FE81FB
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserBitMask128
	static System.Void GetUsers(System.Int32 bitset, System.Int32 userOffset, Unity.Collections.NativeList`1<System.Byte> users)

		if (bitset != 0)
		    System.Int64 local3 = 0x4330000000000000

		    if (bitset != 0)
		        bitset += local3
		        bitset += 1
		    else
		    endif
            

		    users.Add()
		    System.Int32 local5 = bitset - 1

		    while (bitset == 0)
		    endwhile
            
		    goto INSN_180FE82C4
            
		endif
        
		return



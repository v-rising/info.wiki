Type: FmodEventGuid


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	System.Boolean Equals(Stunlock.Fmod.FmodEventGuid other)

		if (constant2 == constant1)

		    if ( == constant3)

		        if ( == constant3)
		            System.Boolean local2 =  == constant3
		            return local2
		        endif
                
		        ulong local3 = 0
		        return local3



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)
		            local4 = obj

		            if ( == local4)
		                local5 = obj

		                if ( == constant9)
		                    local6 = obj
		                    System.Boolean local7 =  == constant9
		                    return local7
		                endif
                        
		                ulong local8 = 0
		                return local8
		            endif
                    

		            System.Boolean boolean = .Equals(obj) //(Object obj)
		            return boolean
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	static System.Boolean op_Equality(Stunlock.Fmod.FmodEventGuid a, Stunlock.Fmod.FmodEventGuid b)

		if (constant2 == constant1)

		    if ( == constant3)

		        if ( == constant3)
		            System.Boolean local2 =  == constant3
		            return local2
		        endif
                
		        ulong local3 = 0
		        return local3



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	static System.Boolean op_Inequality(Stunlock.Fmod.FmodEventGuid a, Stunlock.Fmod.FmodEventGuid b)

		if (a == constant2)

		    if (a == constant3)

		        if (constant5 == constant3)
		            System.Boolean local3 = constant5 != constant3
		            return local3
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	System.Int32 GetHashCode()
		System.Int64 local1 = constant2 * 0x6E050B01
		ulong local7 = 0
		System.Int64 local8 = il2cppMethodInfo * 0x7F3DD499
		 += local8
		local1 += constant2
		local7 += local1
		return local7



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	System.String ToString()
		ulong local1 = 0
		ulong local3 = 0

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Stunlock.Fmod.FmodEventGuid>()

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Guid>()
		System.Boolean local6 = int32 == int322

		UnityEngine.Assertions.Assert.IsTrue(local6) //(Boolean condition)
		ulong local8 = 0

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Hash128>()

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()

		System.String string = .ToString()
		return string



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	static System.Guid ToSystemGuid(Stunlock.Fmod.FmodEventGuid eventGuid)
		ulong local1 = 0

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Stunlock.Fmod.FmodEventGuid>()

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Guid>()
		System.Boolean local4 = int32 == int322

		UnityEngine.Assertions.Assert.IsTrue(local4) //(Boolean condition)
		ulong local6 = 0

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Hash128>()

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		eventGuid.Value = local6
		return eventGuid



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEventGuid
	static Stunlock.Fmod.FmodEventGuid FromSystemGuid(System.Guid guid)
		ulong local1 = 0

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Stunlock.Fmod.FmodEventGuid>()

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Guid>()
		System.Boolean local4 = int32 == int322

		UnityEngine.Assertions.Assert.IsTrue(local4) //(Boolean condition)
		ulong local6 = 0

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Hash128>()

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		guid._a = local6
		return guid



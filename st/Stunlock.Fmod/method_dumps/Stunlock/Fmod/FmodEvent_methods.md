Type: FmodEvent


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodEvent
	Stunlock.Fmod.FmodEventGuid ToFmodEventGuid()
		. = 18446744073709551614

		this..ctor()

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Stunlock.Fmod.FmodEventGuid>()

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Guid>()
		System.Boolean local6 = int32 == int322

		UnityEngine.Assertions.Assert.IsTrue(local6) //(Boolean condition)
		ulong local8 = 0

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Hash128>()

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		ulong local11 = 0
		return constant19



Type: ByteArray


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	static Stunlock.Network.Steam.Wrapper.ByteArray Allocate(System.Int32 length, System.Boolean temporaryAllocation)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		..ctor()
		length.m_value = local2
		return length



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	System.Void Resize(System.Int32 newLength, System.Boolean temporaryAllocation)
		throw new System.MissingMethodException()
		ulong local4 = 0

		..ctor()
		this.Data = local4
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	System.Void Dispose()

		this.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	System.Void CopyToUnmanaged(System.IntPtr target, System.Int32 byteCount)

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()

		System.Buffer.MemoryCopy()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	System.Void CopyFromUnmanaged(System.IntPtr source, System.Int32 byteCount)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()

		System.Buffer.MemoryCopy()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	static Unity.Collections.NativeArray`1<System.Byte> op_Implicit(Stunlock.Network.Steam.Wrapper.ByteArray b)
		b.Data = constant1
		return b



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.ByteArray
	static Stunlock.Network.Steam.Wrapper.ByteArray op_Implicit(Unity.Collections.NativeArray`1<System.Byte> b)
		b.m_Buffer = constant1
		return b



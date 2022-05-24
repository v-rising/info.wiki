Type: WriteToDiskJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/WriteToDiskJob
	System.Void Execute()

		System.String string = .ToString()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		System.Int32 value = .Value

		System.Boolean boolean = ProjectM.SerializePersistenceSystemV2/WriteToDiskJob.TryWriteToDisk()

		if (boolean != False)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/WriteToDiskJob
	static System.Boolean TryWriteToDisk(System.String targetPath, Unity.Collections.NativeArray`1<System.Byte> data, System.Int32 bitCount, System.Boolean expectMoreThanZeroBytes)
		. = 18446744073709551614
		ulong local5 = 0

		System.String directoryName = System.IO.Path.GetDirectoryName(targetPath) //(String path)

		System.Boolean boolean = System.IO.Directory.Exists(directoryName) //(String path)

		if (boolean != False)

		    System.Int32 int32 = Stunlock.Network.NetUtility.BytesToHoldBits(bitCount) //(Int32 numBits)

		    System.IO.FileStream fileStream = System.IO.File.Create(targetPath) //(String path)

		    if (int32 > 0)

		        System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()
		        System.IO.UnmanagedMemoryStream unmanagedMemoryStream = new System.IO.UnmanagedMemoryStream()
		        bitCount = int32

		        unmanagedMemoryStream..ctor()
		        ulong local17 = 0
		        ulong local18 = 0

		        System.Int64 int64 = unmanagedMemoryStream.Seek(local18, local17) //(Int64 offset, SeekOrigin loc)

		        unmanagedMemoryStream.CopyTo(fileStream, int32) //(Stream destination, Int32 bufferSize)

		        if (unmanagedMemoryStream != 0)
		        endif
                

		        if (local5 != 0)
                    goto INSN_18474A34C
                endif

		        if (local21 == 0)
                    goto INSN_18474A132
                endif
		        System.UInt32 local24 = local21 - 1

		        if ( != 129)
                    goto INSN_18474A132
                endif
		    else

		        if ( != 0)

		            System.String string = System.String.Format("SaveFile was {0} bytes long, which is unexpected. Target path: {1}", fileStream, targetPath) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                

		        fileStream.Flush()
		        local5 += 1

		        if (fileStream == 0)
                    goto INSN_18474A1F7
                endif

		        INSN_18474A1F7:

		        if (local5 != 0)
                    goto INSN_18474A361
                endif

		        if (local5 == 0)
                    goto INSN_18474A219
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 187)
                    goto INSN_18474A219
                endif

		        INSN_18474A219:

		        if (fileStream == 0)
                    goto INSN_18474A26E
                endif

		        System.String string2 = fileStream.ToString()

		        INSN_18474A26E:

		        System.String string3 = System.String.Concat("PersistenceV2 - Serializing to disk threw exception: ", string2) //(String str0, String str1)

		        UnityEngine.Debug.LogError(string3) //(Object message)

		        if (local5 != 0)
                    goto INSN_18474A371
                endif
		    else

		        System.String string4 = System.String.Concat("PersistenceV2 - Couldn't write ", targetPath, ". Target directory didn't exist.") //(String str0, String str1, String str2)

		        UnityEngine.Debug.LogError(string4) //(Object message)
		        ulong local42 = 0
		    endif
            
		    return local42
		    throw new System.NullReferenceException()

		    INSN_18474A34C:
		    throw new System.NullReferenceException()

		    INSN_18474A361:

		    INSN_18474A371:



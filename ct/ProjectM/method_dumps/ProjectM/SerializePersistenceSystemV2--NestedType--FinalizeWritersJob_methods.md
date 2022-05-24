Type: FinalizeWritersJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/FinalizeWritersJob
	System.Void Execute()
		ulong local2 = 0
		System.Int64 local3 = 1
		System.Int32 m_Length = this.WriterJobsSuccessful.m_Length

		if (m_Length > 0)
		    System.Int32 1 = 1

		    if (m_Length == 0)

		        if (local3 == 0)
		            ulong local6 = 0
		            System.Int64 local7 = 1

		            this.Cleanup(local7, local7, local6, local2) //(Boolean deleteTempPath, Boolean deleteTargetPath, Boolean moveBackupBack, String bkpPath)
		        else

		            System.String string = this.ToString()

		            System.String string2 = .ToString()

		            System.String string3 = .ToString()
		            ulong local14 = 0

		            System.String freeTempDirectoryPath = ProjectM.SerializePersistenceSystemV2.GetFreeTempDirectoryPath()

		            System.String string4 = System.IO.Path.Combine(string, "Header.save") //(String path1, String path2)

		            System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		            if (boolean != False)

		                System.IO.File.Copy(string2, string4) //(String sourceFileName, String destFileName)

		                System.Boolean boolean2 = System.IO.Directory.Exists(string3) //(String path)

		                if (boolean2 != False)

		                    ProjectM.SerializePersistenceSystemV2.MoveDirectory(string3, freeTempDirectoryPath) //(String sourcePath, String targetPath)
		                endif
                        

		                System.Boolean boolean3 = System.IO.Directory.Exists(string) //(String path)

		                if (boolean3 == False)
                            goto INSN_181BEB708
                        endif

		                ProjectM.SerializePersistenceSystemV2.MoveDirectory(string, string3) //(String sourcePath, String targetPath)

		                System.Boolean boolean4 = System.IO.Directory.Exists(freeTempDirectoryPath) //(String path)

		                if (boolean4 == False)
                            goto INSN_181BEADE2
                        endif

		                ProjectM.SerializePersistenceSystemV2.DeleteDirectory(freeTempDirectoryPath) //(String path)

		                INSN_181BEADE2:
		                System.IO.DirectoryInfo directoryInfo = new System.IO.DirectoryInfo()

		                directoryInfo..ctor(string3) //(String path)

		                System.IO.FileInfo[] files = directoryInfo.GetFiles()

		                if (local2 < files.Length)
		                    System.IO.FileInfo fileInfo = files[local2]
		                    ulong local36 = 0

		                    System.Int64 length = fileInfo.Length
		                    local2 += length
		                    local2 += 1
		                endwhile
                        
		                goto INSN_181BEB5F1
                        

		                System.String string5 = System.String.Format("PersistenceV2 - Failed analyzing resulting size of save folder.
                        Exception: {0}", local36) //(String format, Object arg0)

		                UnityEngine.Debug.LogWarning(string5) //(Object message)
		                ulong local41 = 0
		                System.Int64 local43 = 4
		                System.Object[] local44 = new System.Object[4]

		                if (local45 == 0)
                            goto INSN_181BEAF84
                        endif

		                if (local45 == 0)
                            goto INSN_181BEB60C
                        endif

		                INSN_181BEAF84:
		                local44[0] = local45

		                if (constant55 == 0)
                            goto INSN_181BEAFF5
                        endif

		                if (constant55 == 0)
                            goto INSN_181BEB61C
                        endif

		                INSN_181BEAFF5:
		                local44[1] = constant55

		                if (constant63 == 0)
                            goto INSN_181BEB065
                        endif

		                if (constant63 == 0)
                            goto INSN_181BEB62C
                        endif

		                INSN_181BEB065:
		                local44[2] = constant63

		                if (constant63 == 0)
                            goto INSN_181BEB0BF
                        endif

		                if (constant63 == 0)
                            goto INSN_181BEB63C
                        endif

		                INSN_181BEB0BF:
		                local44[3] = constant63

		                System.String string6 = System.String.Format("
                        [SerializeChunksJob {0}] FirstArchetype {1}, ArchetypeCount {2}, ChunkCount {3}", local44) //(String format, Object[] args)

		                System.String string7 = System.String.Concat(local42, string6) //(String str0, String str1)
		                local41 += 1
		                local41 += 12
		                System.Int64 local53 = 4
		                System.Object[] local54 = new System.Object[4]

		                if (string3 == 0)
                            goto INSN_181BEB15D
                        endif

		                if (local54 == 0)
                            goto INSN_181BEB5FC
                        endif

		                INSN_181BEB15D:
		                local54[0] = string3
		                 += 1568

		                System.Int32 value = .Value

		                if (value == 0)
                            goto INSN_181BEB1C7
                        endif

		                if (value == 0)
                            goto INSN_181BEB6A2
                        endif

		                INSN_181BEB1C7:
		                local54[1] = value

		                if (local56 == constant97)
                            goto INSN_181BEB216
                        endif

		                if (local56 == constant99)
                            goto INSN_181BEB6C2
                        endif

		                INSN_181BEB216:
		                local54[2] = local56

		                if (string7 == 0)
                            goto INSN_181BEB24C
                        endif

		                if (local56 == constant104)
                            goto INSN_181BEB6E2
                        endif

		                INSN_181BEB24C:
		                local54[3] = string7

		                System.String string8 = System.String.Format("PersistenceV2 - Finished Saving to '{0}'
                        Total Persistent ChunkCount {1}. Total Save Size: {2} Bytes.
                        
                        Chunk Job Distribution:{3}", local54) //(String format, Object[] args)

		                UnityEngine.Debug.Log(string8) //(Object message)

		                System.Int32 value2 = .Value

		                if (local41 == value2)
                            goto INSN_181BEB5C9
                        endif

		                System.Int32 value3 = .Value

		                System.String string9 = System.String.Format("PersistenceV2 - We expected to serialize '{0} chunks but only serialize {1} in the jobs. Look into this.", value3, local62) //(String format, Object arg0, Object arg1)

		                System.String string10 = System.String.Format("PersistenceV2 - Failed cleaning up backup temp path '{0}'.
                        Exception: {1}", local41, value3) //(String format, Object arg0, Object arg1)

		                UnityEngine.Debug.LogWarning(string10) //(Object message)
		                ulong local68 = 0

		                System.String string11 = System.String.Format()

		                UnityEngine.Debug.LogError(string11) //(Object message)
		                System.Int64 local71 = 1

		                value3.Cleanup(local71, local71, local71, local41) //(Boolean deleteTempPath, Boolean deleteTargetPath, Boolean moveBackupBack, String bkpPath)

		                System.String string12 = System.String.Format()

		                UnityEngine.Debug.LogError(string12) //(Object message)
		                ulong local75 = 0
		                ulong local76 = 0
		                ulong local77 = 0
		                System.Int64 local78 = 1

		                value3.Cleanup(local78, local77, local76, local41) //(Boolean deleteTempPath, Boolean deleteTargetPath, Boolean moveBackupBack, String bkpPath)

		                System.String string13 = System.String.Format()

		                UnityEngine.Debug.LogError(string13) //(Object message)
		                ulong local82 = 0
		                ulong local83 = 0
		                ulong local84 = 0
		                System.Int64 local85 = 1

		                value3.Cleanup(local85, local84, local83, local41) //(Boolean deleteTempPath, Boolean deleteTargetPath, Boolean moveBackupBack, String bkpPath)
		            else

		                System.String string14 = System.String.Concat("Temp Serialized Header did not exist. This should never occur. Path ", string2) //(String str0, String str1)

		                UnityEngine.Debug.LogError(string14) //(Object message)
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()

		            INSN_181BEB5F1:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_181BEB5FC:

		            INSN_181BEB60C:

		            INSN_181BEB61C:

		            INSN_181BEB62C:

		            INSN_181BEB63C:



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/FinalizeWritersJob
	System.Void Cleanup(System.Boolean deleteTempPath, System.Boolean deleteTargetPath, System.Boolean moveBackupBack, System.String bkpPath)
		. = 18446744073709551614

		System.String string = this.ToString()

		System.String string2 = .ToString()

		if (deleteTempPath != False)

		    System.Boolean boolean = System.IO.Directory.Exists(string) //(String path)

		    if (boolean != False)

		        ProjectM.SerializePersistenceSystemV2.DeleteDirectory(string) //(String path)
		    endif
            

		    System.String string3 = System.String.Format()

		    UnityEngine.Debug.LogWarning(string3) //(Object message)

		    if (constant13 == 0)
                goto INSN_181BEA8CC
            endif

		    System.Boolean boolean2 = System.IO.Directory.Exists(string2) //(String path)

		    if (boolean2 == False)
                goto INSN_181BEA8CC
            endif

		    ProjectM.SerializePersistenceSystemV2.DeleteDirectory(string2) //(String path)

		    INSN_181BEA8CC:

		    System.String string4 = System.String.Format("PersistenceV2 - Failed cleaning up TargetPath '{0}' after failed save.
            Exception: {1}", string2, string) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogWarning(string4) //(Object message)

		    if ( == 0)
                goto INSN_181BEA970
            endif

		    System.Boolean boolean3 = System.IO.Directory.Exists()

		    if (boolean3 == False)
                goto INSN_181BEA970
            endif

		    ProjectM.SerializePersistenceSystemV2.MoveDirectory()

		    INSN_181BEA970:
		    System.String[] local24 = new System.String[6]
		    local24[0] = "PersistenceV2 - Failed moving backup path '"
		    local24[1] = constant34
		    local24[2] = "' back to TargetPath '"
		    local24[3] = string2
		    local24[4] = "' after failed save. "

		    System.String string5 = string.ToString()
		    local24[5] = string5

		    System.String string6 = System.String.Concat(local24) //(String[] values)

		    UnityEngine.Debug.LogError(string6) //(Object message)
		    return
		    throw new System.NullReferenceException()



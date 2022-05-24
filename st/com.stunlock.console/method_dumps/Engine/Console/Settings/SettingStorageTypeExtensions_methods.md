Type: SettingStorageTypeExtensions


	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.SettingStorageTypeExtensions
	static System.String GetTypeName(Engine.Console.Settings.SettingStorageType type)

		if (constant8 != 0)

		    if (constant8 != 0)

		        if (constant8 != 0)

		            if (constant8 != 0)

		                if (constant8 == 1)
		                    return "Boolean"
		                endif
                        
		                return "Float"
		            endif
                    
		            return "Double"
		        endif
                
		        return "Integer"
		    endif
            
		    return "String"
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.SettingStorageTypeExtensions
	static System.Type GetRealType(Engine.Console.Settings.SettingStorageType storageType)

		if (constant9 != 0)

		    if (constant9 != 0)

		        if (constant9 != 0)

		            if (constant9 != 0)

		                if (constant9 == 1)
		                else
		                else
		                else
		                else
		                endif
                        

		                System.Type typeFromHandle = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                return typeFromHandle
		            endif
                    
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            System.String string = System.String.Concat()
		            System.NotImplementedException notImplementedException = new System.NotImplementedException()

		            notImplementedException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.SettingStorageTypeExtensions
	static System.Void SetSettingOnDisk(Engine.Console.Settings.SettingStorageType storageType, System.String settingName, System.Object setting)
		System.Int32 local3 = storageType.value__
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		System.Boolean hasSettingManager = Settings.HasSettingManager

		if (hasSettingManager != False)

		    if (local3 != 0)

		        if (local3 != 0)

		            if (local3 != 0)

		                if (local3 != 0)

		                    if (local3 == 1)
		                          = hasSettingManager.
		                        ulong local8 = 0
		                        local9 = setting

		                        if (local8 < local10)
		                            local8 += local8
		                            local8 += 1
		                        endif
                                
		                        local12 = setting
		                    endif
                            
		                    return
		                    Settings += Settings
		                    hasSettingManager += 
		                endif
                        
		                  = hasSettingManager.
		                ulong local14 = 0
		                local15 = setting

		                if (local14 >= local16)
                            goto INSN_183DE7C97
                        endif
		                local14 += local14
		                local14 += 1

		                INSN_183DE7C97:
		                  = local14.
		                local3 += local3
		                local14 += 360
		                local14 += constant60
		                  = local14.
		            endif
                    
		              = hasSettingManager.
		            ulong local19 = 0

		            if (local19 >= local20)
                        goto INSN_183DE7D87
                    endif
		            local19 += local19
		            local19 += 1

		            INSN_183DE7D87:
		              = local19.
		            local3 += local3
		            local19 += 392
		            local19 += constant75
		        endif
                
		          = hasSettingManager.
		        ulong local23 = 0
		        local24 = setting

		        if (local23 >= local25)
                    goto INSN_183DE7E67
                endif
		        local23 += local23
		        local23 += 1

		        INSN_183DE7E67:
		          = local23.
		        local3 += local3
		        local23 += 376
		        local23 += constant90
		          = local23.
		    endif
            
		      = hasSettingManager.

		    if (setting == 0)
                goto INSN_183DE7F02
            endif

		    if (setting == 0)
                goto INSN_183DE7F3E
            endif

		    INSN_183DE7F02:
		    throw new System.NullReferenceException()
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("SetSettingOnDisk: No SettingManger exists.") //(String message)



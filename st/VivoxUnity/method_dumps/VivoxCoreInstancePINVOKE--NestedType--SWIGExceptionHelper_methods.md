Type: SWIGExceptionHelper


	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SWIGRegisterExceptionCallbacks_VivoxCoreInstance(VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate applicationDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate arithmeticDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate divideByZeroDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate indexOutOfRangeDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate invalidCastDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate invalidOperationDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate ioDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate nullReferenceDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate outOfMemoryDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate overflowDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate systemExceptionDelegate)
		. = 11
		. = 48
		. = 0
		. = 2
		. = 88
		. = 0

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SWIGRegisterExceptionCallbacksArgument_VivoxCoreInstance(VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate argumentDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate argumentNullDelegate, VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate argumentOutOfRangeDelegate)
		. = 11
		. = 56

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingApplicationException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.ApplicationException applicationException = new System.ApplicationException()

		applicationException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(applicationException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingArithmeticException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.ArithmeticException arithmeticException = new System.ArithmeticException()

		arithmeticException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(arithmeticException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingDivideByZeroException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.DivideByZeroException divideByZeroException = new System.DivideByZeroException()

		divideByZeroException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(divideByZeroException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingIndexOutOfRangeException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.IndexOutOfRangeException indexOutOfRangeException = new System.IndexOutOfRangeException()

		indexOutOfRangeException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(indexOutOfRangeException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingInvalidCastException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.InvalidCastException invalidCastException = new System.InvalidCastException()

		invalidCastException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(invalidCastException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingInvalidOperationException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(invalidOperationException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingIOException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.IO.IOException iOException = new System.IO.IOException()

		iOException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(iOException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingNullReferenceException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.NullReferenceException nullReferenceException = new System.NullReferenceException()

		nullReferenceException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(nullReferenceException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingOutOfMemoryException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.OutOfMemoryException outOfMemoryException = new System.OutOfMemoryException()

		outOfMemoryException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(outOfMemoryException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingOverflowException(System.String message)

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.OverflowException overflowException = new System.OverflowException()

		overflowException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(overflowException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingSystemException(System.String message)
		ulong local1 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.SystemException systemException = new System.SystemException()

		systemException..ctor(message, exception) //(String message, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(systemException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingArgumentException(System.String message, System.String paramName)
		ulong local2 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(message, paramName, exception) //(String message, String paramName, Exception innerException)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(argumentException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingArgumentNullException(System.String message, System.String paramName)
		ulong local2 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()

		if (exception != 0)

		    System.String message = exception.Message

		    System.String string = System.String.Concat(message, " Inner Exception: ", message) //(String str0, String str1, String str2)
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor(paramName, message) //(String paramName, String message)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(argumentNullException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void SetPendingArgumentOutOfRangeException(System.String message, System.String paramName)
		ulong local2 = 0

		System.Exception exception = VivoxCoreInstancePINVOKE/SWIGPendingException.Retrieve()

		if (exception != 0)

		    System.String message = exception.Message

		    System.String string = System.String.Concat(message, " Inner Exception: ", message) //(String str0, String str1, String str2)
		endif
        
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor(paramName, message) //(String paramName, String message)

		VivoxCoreInstancePINVOKE/SWIGPendingException.Set(argumentOutOfRangeException) //(Exception e)
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	static System.Void .cctor()
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		ulong local1 = 0
		exceptionDelegate.method_ptr = SetPendingApplicationException
		exceptionDelegate.method = SetPendingApplicationException
		exceptionDelegate.m_target = local1
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate2 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate2.method_ptr = SetPendingArithmeticException
		exceptionDelegate2.method = SetPendingArithmeticException
		exceptionDelegate2.m_target = local1
		 += 8
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate2
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate3 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate3.method_ptr = SetPendingDivideByZeroException
		exceptionDelegate3.method = SetPendingDivideByZeroException
		exceptionDelegate3.m_target = local1
		 += 16
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate3
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate4 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate4.method_ptr = SetPendingIndexOutOfRangeException
		exceptionDelegate4.method = SetPendingIndexOutOfRangeException
		exceptionDelegate4.m_target = local1
		 += 24
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate4
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate5 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate5.method_ptr = SetPendingInvalidCastException
		exceptionDelegate5.method = SetPendingInvalidCastException
		exceptionDelegate5.m_target = local1
		 += 32
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate5
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate6 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate6.method_ptr = SetPendingInvalidOperationException
		exceptionDelegate6.method = SetPendingInvalidOperationException
		exceptionDelegate6.m_target = local1
		 += 40
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate6
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate7 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate7.method_ptr = SetPendingIOException
		exceptionDelegate7.method = SetPendingIOException
		exceptionDelegate7.m_target = local1
		 += 48
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate7
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate8 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate8.method_ptr = SetPendingNullReferenceException
		exceptionDelegate8.method = SetPendingNullReferenceException
		exceptionDelegate8.m_target = local1
		 += 56
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate8
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate9 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate9.method_ptr = SetPendingOutOfMemoryException
		exceptionDelegate9.method = SetPendingOutOfMemoryException
		exceptionDelegate9.m_target = local1
		 += 64
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate9
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate10 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate10.method_ptr = SetPendingOverflowException
		exceptionDelegate10.m_target = local1
		exceptionDelegate10.method = SetPendingOverflowException
		 += 72
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate10
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate exceptionDelegate11 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate()
		exceptionDelegate11.method_ptr = SetPendingSystemException
		exceptionDelegate11.method = SetPendingSystemException
		exceptionDelegate11.m_target = local1
		 += 80
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionDelegate11
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate exceptionArgumentDelegate = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate()
		exceptionArgumentDelegate.method_ptr = SetPendingArgumentException
		exceptionArgumentDelegate.method = SetPendingArgumentException
		exceptionArgumentDelegate.m_target = local1
		 += 88
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionArgumentDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate exceptionArgumentDelegate2 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate()
		exceptionArgumentDelegate2.method_ptr = SetPendingArgumentNullException
		exceptionArgumentDelegate2.method = SetPendingArgumentNullException
		exceptionArgumentDelegate2.m_target = local1
		 += 96
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionArgumentDelegate2
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate exceptionArgumentDelegate3 = new VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate()
		exceptionArgumentDelegate3.method_ptr = SetPendingArgumentOutOfRangeException
		exceptionArgumentDelegate3.method = SetPendingArgumentOutOfRangeException
		exceptionArgumentDelegate3.m_target = local1
		 += 104
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate = exceptionArgumentDelegate3
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate applicationDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.applicationDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate arithmeticDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.arithmeticDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate divideByZeroDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.divideByZeroDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate invalidOperationDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.invalidOperationDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate indexOutOfRangeDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.indexOutOfRangeDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate invalidCastDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.invalidCastDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate ioDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.ioDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate nullReferenceDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.nullReferenceDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate outOfMemoryDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.outOfMemoryDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate overflowDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.overflowDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionDelegate systemDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.systemDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate argumentDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.argumentDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate argumentNullDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.argumentNullDelegate
		VivoxCoreInstancePINVOKE/SWIGExceptionHelper/ExceptionArgumentDelegate argumentOutOfRangeDelegate = VivoxCoreInstancePINVOKE/SWIGExceptionHelper.argumentOutOfRangeDelegate

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGExceptionHelper
	System.Void .ctor()

		base..ctor()
		return



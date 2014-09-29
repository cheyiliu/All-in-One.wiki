# binder
## binder on java side
 * class hierarchy

```
public interface IXXService extends android.os.IInterface{
   // API define
   public void API1(java.lang.String arg1, java.lang.String arg2, java.lang.String arg3)
            throws android.os.RemoteException;
}
```


```
public static abstract class IXXService.Stub extends android.os.Binder implements IXXService{
        private static final java.lang.String DESCRIPTOR = "your.package.IXXService";

        /** Construct the stub at attach it to the interface. */
        public Stub()
        {
            this.attachInterface(this, DESCRIPTOR);
        }

        /**
         * Cast an IBinder object into an
         * com.ccdt.itvision.service.authentication.IAuthenticationService
         * interface, generating a proxy if needed.
         */
        public static com.ccdt.itvision.service.authentication.IAuthenticationService asInterface(
                android.os.IBinder obj)
        {
            if ((obj == null)) {
                return null;
            }
            android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (((iin != null) && (iin instanceof com.ccdt.itvision.service.authentication.IAuthenticationService))) {
                return ((com.ccdt.itvision.service.authentication.IAuthenticationService) iin);
            }
            return new com.ccdt.itvision.service.authentication.IAuthenticationService.Stub.Proxy(
                    obj);
        }

        @Override
        public android.os.IBinder asBinder()
        {
            return this;
        }

        @Override
        public boolean onTransact(int code, android.os.Parcel data, android.os.Parcel reply,
                int flags) throws android.os.RemoteException
        {
            switch (code)
            {
                case INTERFACE_TRANSACTION: {
                    reply.writeString(DESCRIPTOR);
                    return true;
                }
                case TRANSACTION_API1: {
                    data.enforceInterface(DESCRIPTOR);
                    java.lang.String _arg0;
                    _arg0 = data.readString();
                    java.lang.String _arg1;
                    _arg1 = data.readString();
                    java.lang.String _arg2;
                    _arg2 = data.readString();
                    this.API1(_arg0, _arg1, _arg2);
                    reply.writeNoException();
                    return true;
                }
               
            }
            return super.onTransact(code, data, reply, flags);
        }


        static final int TRANSACTION_API1 = (android.os.IBinder.FIRST_CALL_TRANSACTION + 0);

    }
```


```
 private static class IXXService.Stub.Proxy implements IXXService
        {
            private android.os.IBinder mRemote;

            Proxy(android.os.IBinder remote)
            {
                mRemote = remote;
            }

            @Override
            public android.os.IBinder asBinder()
            {
                return mRemote;
            }

            public java.lang.String getInterfaceDescriptor()
            {
                return DESCRIPTOR;
            }

            @Override
            public void API1(java.lang.String arg1, java.lang.String arg2,
                    java.lang.String arg3) throws android.os.RemoteException
            {
                android.os.Parcel _data = android.os.Parcel.obtain();
                android.os.Parcel _reply = android.os.Parcel.obtain();
                try {
                    _data.writeInterfaceToken(DESCRIPTOR);
                    _data.writeString(arg1);
                    _data.writeString(arg2);
                    _data.writeString(arg3);
                    mRemote.transact(Stub.TRANSACTION_API1, _data, _reply, 0);
                    _reply.readException();
                } finally {
                    _reply.recycle();
                    _data.recycle();
                }
            }

        }
```

 * call sequence
bindService, onBind 

## binder on native side
 * class hierarchy

 * call sequence

# demo:
https://github.com/cheyiliu/testBinder  
https://github.com/cheyiliu/BinderDemo

# ref:
http://blog.csdn.net/luoshengyang/article/details/6618363
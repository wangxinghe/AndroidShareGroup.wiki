    import android.content.Context;
    import android.content.pm.PackageInfo;
    import android.content.pm.PackageManager;
    import android.content.pm.PackageManager.NameNotFoundException;
    import android.util.Log;
    
    import java.io.File;
    import java.io.FileNotFoundException;
    import java.io.FileOutputStream;
    import java.io.IOException;
    import java.io.PrintWriter;
    import java.io.StringWriter;
    import java.io.Writer;
    import java.lang.Thread.UncaughtExceptionHandler;
    
    public class CrashHandler implements UncaughtExceptionHandler {
    
        private static CrashHandler instance;
        private Context mContext;
        private int verCode;
    
        private CrashHandler() {
        }
    
        public synchronized static CrashHandler getInstance() {
            if (instance == null) {
                instance = new CrashHandler();
            }
            return instance;
        }
    
        public void init(Context ctx) {
            mContext = ctx;
            verCode = 0;
            Thread.setDefaultUncaughtExceptionHandler(this);
        }
    
        @Override
        public void uncaughtException(Thread thread, Throwable ex) {
            Log.e("CrashHandler", "uncaughtException, thread: " + thread + " name: "
                    + thread.getName() + " id: " + thread.getId() + " exception: " + ex);
            handleException(ex);
        }
    
        private void handleException(Throwable ex) {
            if (ex == null) {
                return;
            }
            collectCrashDeviceInfo(mContext);
            saveCrashInfoToFile(ex);
        }
    
        public void collectCrashDeviceInfo(Context ctx) {
            PackageManager pm = ctx.getPackageManager();
            try {
                PackageInfo pi = pm.getPackageInfo(ctx.getPackageName(), PackageManager.GET_ACTIVITIES);
                if (pi != null) {
                    verCode = pi.versionCode;
                }
            } catch (NameNotFoundException e) {
                e.printStackTrace();
            }
        }
    
        public String saveCrashInfoToFile(Throwable ex) {
            Writer info = new StringWriter();
            PrintWriter printWriter = new PrintWriter(info);
            ex.printStackTrace(printWriter);
            Throwable cause = ex.getCause();
            while (cause != null) {
                cause.printStackTrace(printWriter);
                cause = cause.getCause();
            }
            String result = info.toString();
            printWriter.close();
            long timestamp = System.currentTimeMillis();
            String fileName = "crash-" + timestamp + "-" + verCode +".cr";
            String dir = "/crash/log/";
            File dirFile = new File(dir);
            if (!dirFile.exists())
                dirFile.mkdirs();
            File file = new File(dir + fileName);
            try {
                file.createNewFile();
                FileOutputStream trace = new FileOutputStream(file);
                byte[] bytes = result.getBytes();
                trace.write(bytes);
                trace.close();
                return fileName;
            } catch (FileNotFoundException e) {
                e.printStackTrace();
            } catch (IOException e) {
                e.printStackTrace();
            }
            return null;
        }
    }

Created by Josephus(无敌粥哈哈)，欢迎修改优化。
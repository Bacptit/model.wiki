plugins {
    id 'com.android.application'
    id 'com.chaquo.python'
}

android {
    namespace 'com.bac.dlapp'
    compileSdk 34

    flavorDimensions += "pyVersion"
    productFlavors {
        create("py38") { dimension = "pyVersion" }
        create("py39") { dimension = "pyVersion" }
    }

    sourceSets {
        main {
            assets.srcDirs = ['src/main/assets', 'src/main/assets/']
        }
    }

    defaultConfig {
        applicationId "com.bac.dlapp"
        minSdk 29
        targetSdk 33
        versionCode 1
        versionName "1.0"

        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
        sourceSets {
            main{
                python{
                    srcDirs = ['src/main/python']
                }
            }
        }

        ndk {
            // On Apple silicon, you can omit x86_64.
            abiFilters "arm64-v8a", "x86_64"
        }
        aaptOptions {
            noCompress "tflite"
            noCompress "lite"
        }

//        python {
//            pip {
//                install "setuptools==39.1.0"
//                install "numpy==1.20.3"
//                install "numba==0.51.0"
//                install "librosa==0.9.2"
//                install "cantools==39.3.0"
//                install "bitstruct==8.17.0"
//                install "msgpack==1.0.6"
//            }
//        }

        python {
            version "3.8"
            pip {
                // A requirement specifier, with or without a version number:
                install "scipy"
//                install "requests==2.24.0"
//                install "setuptools==39.1.0"
//                  install "numpy==1.20.3"
//                install "numba==0.51.0"
                install "librosa==0.9.2"
                install "resampy==0.3.1"
//                install "cantools==39.3.0"
//                install "bitstruct==8.17.0"
//                install "msgpack==1.0.6"

                // An sdist or wheel filename, relative to the project directory:
                // install "MyPackage-1.2.3-py2.py3-none-any.whl"

                // A directory containing a setup.py, relative to the project
                // directory (must contain at least one slash):
                //   install "./MyPackage"

                // "-r"` followed by a requirements filename, relative to the
                // project directory:
                //    install "-r", "requirements.txt"
            }
        }
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    ndkVersion '25.2.9519653'
}

chaquopy {
    defaultConfig { }
    productFlavors { }
    sourceSets { }

    productFlavors {
        getByName("py38") { version = "3.8" }
    }
}

dependencies {
    implementation 'org.json:json:20171018'
    implementation 'androidx.appcompat:appcompat:1.7.0'
    implementation 'com.google.android.material:material:1.12.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    testImplementation 'androidx.arch.core:core-testing:2.2.0'
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.2.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.6.1'
//    implementation ('org.tensorflow:tensorflow-lite:2.3.0') {
//        exclude group: 'org.tensorflow', module: 'tensorflow-lite-api'
//    }
    // Import tflite dependencies
    // The GPU delegate library is optional. Depend on it as needed.
    implementation 'org.tensorflow:tensorflow-lite-support:0.0.0-nightly-SNAPSHOT'
    implementation 'com.microsoft.onnxruntime:onnxruntime-training-android:latest.release'
}
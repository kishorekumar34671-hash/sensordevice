# Ex.No:4 Develop a simple application to display the avaliable sensor in android mobile devices using Sensor Manager in android studio.


## AIM:

To develop a sensor application to use the sensor manager class to identify and get the list of available sensors on a device. in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as Sensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display avaliable sensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the avaliable sensor in android mobile devices”.
Developed by:B KISHORE KUMAR 
Registeration Number :212225240073
*/



activity_main.xml



<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/bg_dark"
    tools:context=".MainActivity">

    <!-- Cyberpunk Top Command Bar -->
    <LinearLayout
        android:id="@+id/headerLayout"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:paddingHorizontal="20dp"
        android:paddingVertical="14dp"
        android:gravity="center_vertical"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <LinearLayout
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:orientation="vertical">

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="PROXIMITY.HUD // EX-5"
                android:textColor="@color/neon_cyan"
                android:textSize="16sp"
                android:textStyle="bold"
                android:letterSpacing="0.1" />

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="QUANTUM SENSOR TELEMETRY"
                android:textColor="@color/text_secondary"
                android:textSize="10sp"
                android:letterSpacing="0.05" />
        </LinearLayout>

        <com.google.android.material.chip.Chip
            android:id="@+id/chipSensorStatus"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="ONLINE"
            android:textColor="@color/bg_dark"
            app:chipBackgroundColor="@color/neon_green"
            app:chipIcon="@drawable/ic_radar"
            app:chipIconTint="@color/bg_dark"
            app:textStartPadding="8dp"
            app:textEndPadding="8dp" />
    </LinearLayout>

    <View
        android:id="@+id/headerDivider"
        android:layout_width="0dp"
        android:layout_height="1dp"
        android:background="@color/surface_card"
        app:layout_constraintTop_toBottomOf="@id/headerLayout"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Scrollable Cybernetic Dashboard -->
    <androidx.core.widget.NestedScrollView
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:fillViewport="true"
        app:layout_constraintTop_toBottomOf="@id/headerDivider"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="20dp">

            <!-- HUD Hero Display Card -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/cardHero"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginBottom="20dp"
                app:cardBackgroundColor="@color/surface_dark"
                app:cardCornerRadius="24dp"
                app:cardElevation="8dp"
                app:strokeWidth="2dp"
                app:strokeColor="@color/neon_green">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:gravity="center"
                    android:orientation="vertical"
                    android:padding="32dp">

                    <ImageView
                        android:id="@+id/ivProximityIcon"
                        android:layout_width="64dp"
                        android:layout_height="64dp"
                        android:src="@drawable/ic_proximity"
                        app:tint="@color/neon_green" />

                    <TextView
                        android:id="@+id/tvStatusLabel"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="16dp"
                        android:text="FAR"
                        android:textColor="@color/neon_green"
                        android:textSize="40sp"
                        android:textStyle="bold"
                        android:letterSpacing="0.1" />

                    <TextView
                        android:id="@+id/tvDistanceValue"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="8dp"
                        android:text="DISTANCE: -- CM"
                        android:textColor="@color/text_primary"
                        android:textSize="18sp"
                        android:textStyle="bold"
                        android:letterSpacing="0.05" />

                    <TextView
                        android:id="@+id/tvMaxRangeHint"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="6dp"
                        android:text="MAX RANGE: -- CM"
                        android:textColor="@color/text_secondary"
                        android:textSize="12sp"
                        android:letterSpacing="0.05" />

                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>

            <!-- Hardware Telemetry Matrix -->
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginBottom="12dp"
                android:text="HARDWARE SPEC MATRIX"
                android:textColor="@color/neon_cyan"
                android:textSize="13sp"
                android:textStyle="bold"
                android:letterSpacing="0.1" />

            <GridLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:columnCount="2"
                android:useDefaultMargins="true">

                <!-- Spec 1: Name -->
                <com.google.android.material.card.MaterialCardView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_columnWeight="1"
                    app:cardBackgroundColor="@color/surface_dark"
                    app:cardCornerRadius="16dp"
                    app:strokeColor="@color/surface_card"
                    app:strokeWidth="1dp">
                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:orientation="vertical"
                        android:padding="16dp">
                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="SENSOR"
                            android:textColor="@color/text_secondary"
                            android:textSize="10sp"
                            android:textStyle="bold"
                            android:letterSpacing="0.05" />
                        <TextView
                            android:id="@+id/tvSpecName"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:layout_marginTop="6dp"
                            android:ellipsize="end"
                            android:maxLines="1"
                            android:text="Proximity"
                            android:textColor="@color/neon_cyan"
                            android:textSize="13sp"
                            android:textStyle="bold" />
                    </LinearLayout>
                </com.google.android.material.card.MaterialCardView>

                <!-- Spec 2: Vendor -->
                <com.google.android.material.card.MaterialCardView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_columnWeight="1"
                    app:cardBackgroundColor="@color/surface_dark"
                    app:cardCornerRadius="16dp"
                    app:strokeColor="@color/surface_card"
                    app:strokeWidth="1dp">
                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:orientation="vertical"
                        android:padding="16dp">
                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="VENDOR"
                            android:textColor="@color/text_secondary"
                            android:textSize="10sp"
                            android:textStyle="bold"
                            android:letterSpacing="0.05" />
                        <TextView
                            android:id="@+id/tvSpecVendor"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:layout_marginTop="6dp"
                            android:ellipsize="end"
                            android:maxLines="1"
                            android:text="Unknown"
                            android:textColor="@color/neon_cyan"
                            android:textSize="13sp"
                            android:textStyle="bold" />
                    </LinearLayout>
                </com.google.android.material.card.MaterialCardView>

                <!-- Spec 3: Resolution -->
                <com.google.android.material.card.MaterialCardView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_columnWeight="1"
                    app:cardBackgroundColor="@color/surface_dark"
                    app:cardCornerRadius="16dp"
                    app:strokeColor="@color/surface_card"
                    app:strokeWidth="1dp">
                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:orientation="vertical"
                        android:padding="16dp">
                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="RESOLUTION"
                            android:textColor="@color/text_secondary"
                            android:textSize="10sp"
                            android:textStyle="bold"
                            android:letterSpacing="0.05" />
                        <TextView
                            android:id="@+id/tvSpecResolution"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:layout_marginTop="6dp"
                            android:text="-- CM"
                            android:textColor="@color/neon_cyan"
                            android:textSize="13sp"
                            android:textStyle="bold" />
                    </LinearLayout>
                </com.google.android.material.card.MaterialCardView>

                <!-- Spec 4: Power -->
                <com.google.android.material.card.MaterialCardView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_columnWeight="1"
                    app:cardBackgroundColor="@color/surface_dark"
                    app:cardCornerRadius="16dp"
                    app:strokeColor="@color/surface_card"
                    app:strokeWidth="1dp">
                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:orientation="vertical"
                        android:padding="16dp">
                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="POWER DRAW"
                            android:textColor="@color/text_secondary"
                            android:textSize="10sp"
                            android:textStyle="bold"
                            android:letterSpacing="0.05" />
                        <TextView
                            android:id="@+id/tvSpecPower"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:layout_marginTop="6dp"
                            android:text="-- MA"
                            android:textColor="@color/neon_cyan"
                            android:textSize="13sp"
                            android:textStyle="bold" />
                    </LinearLayout>
                </com.google.android.material.card.MaterialCardView>

            </GridLayout>

            <!-- Terminal Event Log Section -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="24dp"
                android:layout_marginBottom="8dp"
                android:gravity="center_vertical"
                android:orientation="horizontal">

                <TextView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_weight="1"
                    android:text="EVENT STREAM LOG"
                    android:textColor="@color/neon_cyan"
                    android:textSize="13sp"
                    android:textStyle="bold"
                    android:letterSpacing="0.1" />

                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btnClearLog"
                    style="@style/Widget.Material3.Button.TextButton"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="CLEAR"
                    android:textColor="@color/text_secondary"
                    android:textSize="11sp"
                    app:icon="@drawable/ic_refresh"
                    app:iconTint="@color/text_secondary" />
            </LinearLayout>

            <com.google.android.material.card.MaterialCardView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginBottom="32dp"
                app:cardBackgroundColor="@color/surface_dark"
                app:cardCornerRadius="16dp"
                app:strokeColor="@color/surface_card"
                app:strokeWidth="1dp">

                <TextView
                    android:id="@+id/tvEventLog"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:minHeight="120dp"
                    android:padding="16dp"
                    android:fontFamily="monospace"
                    android:text="> SYSTEM INITIALIZED.\n> WAITING FOR PROXIMITY TELEMETRY...\n> WAVE HAND NEAR TOP EARPIECE."
                    android:textColor="@color/neon_green"
                    android:textSize="12sp" />
            </com.google.android.material.card.MaterialCardView>

        </LinearLayout>
    </androidx.core.widget.NestedScrollView>

</androidx.constraintlayout.widget.ConstraintLayout>
```
mainactivity.java
```
package com.example.pmdexp5;

import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.Toast;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

import com.example.pmdexp5.databinding.ActivityMainBinding;

import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private ActivityMainBinding binding;
    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private boolean isSensorPresent = true;
    private final StringBuilder eventLogBuilder = new StringBuilder();
    private final SimpleDateFormat timeFormat = new SimpleDateFormat("HH:mm:ss.SSS", Locale.getDefault());

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EdgeToEdge.enable(this);
        
        binding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        ViewCompat.setOnApplyWindowInsetsListener(binding.main, (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        // Initialize SensorManager & Proximity Sensor
        sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        if (proximitySensor == null) {
            isSensorPresent = false;
            Toast.makeText(this, "Proximity sensor not available on this device!", Toast.LENGTH_LONG).show();
            setupMissingSensorState();
        } else {
            setupSensorSpecs();
        }

        binding.btnClearLog.setOnClickListener(v -> {
            eventLogBuilder.setLength(0);
            eventLogBuilder.append("> LOG CLEARED.\n> WAITING FOR PROXIMITY TELEMETRY...");
            binding.tvEventLog.setText(eventLogBuilder.toString());
        });
    }

    private void setupMissingSensorState() {
        binding.chipSensorStatus.setText("OFFLINE");
        binding.chipSensorStatus.setChipBackgroundColor(ContextCompat.getColorStateList(this, R.color.neon_amber));
        binding.cardHero.setStrokeColor(ContextCompat.getColor(this, R.color.neon_amber));
        binding.ivProximityIcon.setColorFilter(ContextCompat.getColor(this, R.color.neon_amber));
        binding.tvStatusLabel.setText("DISCONNECTED");
        binding.tvStatusLabel.setTextColor(ContextCompat.getColor(this, R.color.neon_amber));
        binding.tvDistanceValue.setText("DISTANCE: N/A");
        binding.tvMaxRangeHint.setText("SENSOR HARDWARE UNAVAILABLE");

        binding.tvSpecName.setText("NONE");
        binding.tvSpecVendor.setText("N/A");
        binding.tvSpecResolution.setText("N/A");
        binding.tvSpecPower.setText("N/A");
        binding.tvEventLog.setText("> ERROR: PROXIMITY SENSOR (Sensor.TYPE_PROXIMITY) NOT FOUND.");
    }

    private void setupSensorSpecs() {
        String name = proximitySensor.getName() != null ? proximitySensor.getName().toUpperCase(Locale.getDefault()) : "PROXIMITY SENSOR";
        String vendor = proximitySensor.getVendor() != null ? proximitySensor.getVendor().toUpperCase(Locale.getDefault()) : "UNKNOWN";
        float maxRange = proximitySensor.getMaximumRange();
        float resolution = proximitySensor.getResolution();
        float power = proximitySensor.getPower();

        binding.tvSpecName.setText(name);
        binding.tvSpecVendor.setText(vendor);
        binding.tvSpecResolution.setText(resolution + " CM");
        binding.tvSpecPower.setText(power + " MA");
        binding.tvMaxRangeHint.setText("MAX RANGE: " + maxRange + " CM");

        updateVisualState(false, maxRange);
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (isSensorPresent && sensorManager != null && proximitySensor != null) {
            sensorManager.registerListener(this, proximitySensor, SensorManager.SENSOR_DELAY_NORMAL);
            binding.chipSensorStatus.setText("ONLINE");
            binding.chipSensorStatus.setChipBackgroundColor(ContextCompat.getColorStateList(this, R.color.neon_green));
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        if (isSensorPresent && sensorManager != null) {
            sensorManager.unregisterListener(this);
            binding.chipSensorStatus.setText("PAUSED");
            binding.chipSensorStatus.setChipBackgroundColor(ContextCompat.getColorStateList(this, R.color.neon_amber));
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {
            float distance = event.values[0];
            float maxRange = proximitySensor.getMaximumRange();

            boolean isNear = distance < maxRange;

            updateVisualState(isNear, distance);
            appendEventLog(isNear ? "NEAR" : "FAR", distance);
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Required by SensorEventListener
    }

    private void updateVisualState(boolean isNear, float distance) {
        int colorAccent = ContextCompat.getColor(this, isNear ? R.color.neon_pink : R.color.neon_green);

        binding.tvStatusLabel.setText(isNear ? "NEAR" : "FAR");
        binding.tvStatusLabel.setTextColor(colorAccent);
        binding.tvDistanceValue.setText(String.format(Locale.getDefault(), "DISTANCE: %.1f CM", distance));
        binding.ivProximityIcon.setColorFilter(colorAccent);
        binding.cardHero.setStrokeColor(colorAccent);
    }

    private void appendEventLog(String state, float distance) {
        String timestamp = timeFormat.format(new Date());
        String logEntry = String.format(Locale.getDefault(), "> [%s] STATE: %s (%.1f CM)\n", timestamp, state, distance);

        if (eventLogBuilder.length() > 1000) {
            eventLogBuilder.setLength(0);
        }
        eventLogBuilder.insert(0, logEntry);
        binding.tvEventLog.setText(eventLogBuilder.toString());
    }
}
```










## OUTPUT
<img width="1920" height="1080" alt="Screenshot 2026-12-01 085622" src="https://github.com/user-attachments/assets/1f9e477a-0b53-4c37-a4c5-85179c9a89d8" />






## RESULT
Thus a Simple Android Application to display the avaliable sensor in android mobile devices using Sensor Manager in Android Studio is developed and executed successfully.

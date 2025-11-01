#include <FS.h>
#include <SD_MMC.h>
#include <WiFi.h>
#include <ESPmDNS.h>
#include <DNSServer.h>
#include <Preferences.h>
#include "remote_log.h"

#define APP_NAME "ESP32-CAM_MJPEG"

// WiFi Station parameters
char hostName[32] = "*******"; // Host name for DDNS
char ST_SSID[32]  = "MP CAMERA"; // Router SSID
char ST_Pass[64]  = "123456789"; // Router password

// Leave following blank for DHCP
char ST_ip[16]  = "";
char ST_sn[16]  = "";
char ST_gw[16]  = "*******";
char ST_ns1[16] = "*******";
char ST_ns2[16] = "";

// Access point Config Portal SSID and Pass
#define ESP_getChipId() ((uint32_t)ESP.getEfuseMac())
String AP_SSID = "CAM_" + String(ESP_getChipId(), HEX);
char   AP_Pass[20] = "123456789";
char   AP_ip[16]  = "*******";
char   AP_sn[16]  = "";
char   AP_gw[16]  = "";

// FTP server default params
char ftp_server[32] = "test.ftp.com";
char ftp_port[6]    = "21";
char ftp_user[32]   = "test";
char ftp_pass[32]   = "test";
char ftp_wd[64]     = "/home/user/";

// mjpeg2sd parameters
char timezone[64] = "GMT0BST,M3.5.0/01,M10.5.0/02";
uint8_t fsizePtr;
uint8_t minSeconds = 5;
bool doRecording = true;
extern uint8_t FPS;
extern bool aviOn;
extern bool autoUpload;
extern byte dbgMode;

bool lampVal = false;
void controlLamp(bool lampVal);
uint8_t nightSwitch = 20;
float motionVal = 8.0;
uint8_t setFPSlookup(uint8_t val);
uint8_t setFPS(uint8_t val);

// Preferences instance
Preferences pref;

// Reset configuration (clears NVS)
bool resetConfig() {
  ESP_LOGI(TAG, "Resetting config...");
  if (!pref.begin(APP_NAME, false)) {
    ESP_LOGE(TAG, "Failed to open config.");
    return false;
  }
  pref.clear();
  pref.end();
  ESP_LOGI(TAG, "Reset complete. Rebooting...");
  delay(1000);
  ESP.restart();
  return true;
}

// Save configuration to NVS
bool saveConfig() {
  ESP_LOGI(TAG, "Saving config...");
  if (!pref.begin(APP_NAME, false)) {
    ESP_LOGE(TAG, "Failed to open config.");
    return false;
  }

  pref.putString("hostName", hostName);
  pref.putString("ST_SSID", ST_SSID);
  pref.putString("ST_Pass", ST_Pass);

  pref.putString("ST_ip", ST_ip);
  pref.putString("ST_gw", ST_gw);
  pref.putString("ST_sn", ST_sn);
  pref.putString("ST_ns1", ST_ns1);
  pref.putString("ST_ns2", ST_ns2);

  pref.putString("timezone", timezone);
  pref.putUShort("framesize", fsizePtr);
  pref.putUChar("fps", FPS);
  pref.putUChar("minf", minSeconds);
  pref.putBool("doRecording", doRecording);
  pref.putFloat("motion", motionVal);
  pref.putBool("lamp", lampVal);
  pref.putBool("aviOn", aviOn);
  pref.putBool("autoUpload", autoUpload);
  pref.putUChar("lswitch", nightSwitch);

  pref.putString("ftp_server", ftp_server);
  pref.putString("ftp_port", ftp_port);
  pref.putString("ftp_user", ftp_user);
  pref.putString("ftp_pass", ftp_pass);
  pref.putString("ftp_wd", ftp_wd);

  // Save camera sensor settings
  sensor_t *s = esp_camera_sensor_get();
  if (s) pref.putBytes("camera_sensor", &s->status, sizeof(camera_status_t));

  pref.end();
  ESP_LOGI(TAG, "Configuration saved successfully.");
  return true;
}

// Load configuration from NVS
bool loadConfig() {
  bool saveDefPrefs = false;
  ESP_LOGI(TAG, "Loading config...");
  AP_SSID.toUpperCase();

  if (!pref.begin(APP_NAME, false)) {
    ESP_LOGE(TAG, "Failed to open config, saving defaults.");
    saveConfig();
    return false;
  }

  pref.getString("hostName", hostName).toCharArray(hostName, sizeof(hostName));
  if (strlen(hostName) < 1) {
    ESP_LOGW(TAG, "Hostname missing, using default %s", AP_SSID.c_str());
    strncpy(hostName, AP_SSID.c_str(), sizeof(hostName) - 1);
    saveDefPrefs = true;
  }

  pref.getString("ST_SSID", ST_SSID).toCharArray(ST_SSID, sizeof(ST_SSID));
  pref.getString("ST_Pass", ST_Pass).toCharArray(ST_Pass, sizeof(ST_Pass));
  ESP_LOGI(TAG, "Loaded SSID: %s", ST_SSID); // hide password for safety

  pref.getString("ST_ip", ST_ip).toCharArray(ST_ip, sizeof(ST_ip));
  pref.getString("ST_gw", ST_gw).toCharArray(ST_gw, sizeof(ST_gw));
  pref.getString("ST_sn", ST_sn).toCharArray(ST_sn, sizeof(ST_sn));
  pref.getString("ST_ns1", ST_ns1).toCharArray(ST_ns1, sizeof(ST_ns1));
  pref.getString("ST_ns2", ST_ns2).toCharArray(ST_ns2, sizeof(ST_ns2));

  fsizePtr = pref.getUShort("framesize", fsizePtr);
  FPS = pref.getUChar("fps", FPS);
  minSeconds = pref.getUChar("minf", minSeconds);
  doRecording = pref.getBool("doRecording", doRecording);
  aviOn = pref.getBool("aviOn", aviOn);
  autoUpload = pref.getBool("autoUpload", autoUpload);
  motionVal = pref.getFloat("motion", motionVal);
  lampVal = pref.getBool("lamp", lampVal);
  nightSwitch = pref.getUChar("lswitch", nightSwitch);
  controlLamp(lampVal);

  pref.getString("timezone", timezone).toCharArray(timezone, sizeof(timezone));
  pref.getString("ftp_server", ftp_server).toCharArray(ftp_server, sizeof(ftp_server));
  pref.getString("ftp_port", ftp_port).toCharArray(ftp_port, sizeof(ftp_port));
  pref.getString("ftp_user", ftp_user).toCharArray(ftp_user, sizeof(ftp_user));
  pref.getString("ftp_pass", ftp_pass).toCharArray(ftp_pass, sizeof(ftp_pass));
  pref.getString("ftp_wd", ftp_wd).toCharArray(ftp_wd, sizeof(ftp_wd));

  // --- Load Camera Sensor ---
  size_t schLen = pref.getBytesLength("camera_sensor");
  if (schLen > 0 && schLen <= sizeof(camera_status_t)) {
    std::unique_ptr<uint8_t[]> buffer(new uint8_t[schLen]);
    size_t bytesRead = pref.getBytes("camera_sensor", buffer.get(), schLen);
    if (bytesRead == sizeof(camera_status_t)) {
      ESP_LOGI(TAG, "Restoring camera sensor settings (%u bytes)", bytesRead);
      camera_status_t *st = (camera_status_t *)buffer.get();
      sensor_t *s = esp_camera_sensor_get();
      if (s) {
        s->set_ae_level(s, st->ae_level);
        s->set_aec2(s, st->aec2);
        s->set_aec_value(s, st->aec_value);
        s->set_agc_gain(s, st->agc_gain);
        s->set_awb_gain(s, st->awb_gain);
        s->set_bpc(s, st->bpc);
        s->set_brightness(s, st->brightness);
        s->set_colorbar(s, st->colorbar);
        s->set_contrast(s, st->contrast);
        s->set_dcw(s, st->dcw);
        s->set_denoise(s, st->denoise);
        s->set_exposure_ctrl(s, st->aec);
        s->set_framesize(s, st->framesize);
        s->set_gain_ctrl(s, st->agc);
        s->set_gainceiling(s, (gainceiling_t)st->gainceiling);
        s->set_hmirror(s, st->hmirror);
        s->set_lenc(s, st->lenc);
        s->set_quality(s, st->quality);
        s->set_raw_gma(s, st->raw_gma);
        s->set_saturation(s, st->saturation);
        s->set_sharpness(s, st->sharpness);
        s->set_special_effect(s, st->special_effect);
        s->set_vflip(s, st->vflip);
        s->set_wb_mode(s, st->wb_mode);
        s->set_whitebal(s, st->awb);
        s->set_wpc(s, st->wpc);
      }
    } else {
      ESP_LOGE(TAG, "Invalid camera sensor data size!");
    }
  }

  pref.end();

  if (saveDefPrefs) {
    ESP_LOGW(TAG, "Saving default config.");
    saveConfig();
  }

  return true;
}

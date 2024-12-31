# Vercel Blob Backup System

This documentation covers the automated backup system that transfers data from Vercel Blob Storage to Dropbox for secure, redundant storage.

## Overview

The backup system performs the following key functions:
- Automatically backs up all files from Vercel Blob to Dropbox
- Creates timestamped backup folders
- Implements intelligent file copying to minimize bandwidth usage
- Handles large files through chunked uploads
- Maintains backup retention policies
- Provides detailed logging and monitoring

## Prerequisites

The system requires the following environment variables:
- `DROPBOX_REFRESH_TOKEN`: OAuth refresh token for Dropbox API access
- `DROPBOX_APP_KEY`: Dropbox application key
- `DROPBOX_APP_SECRET`: Dropbox application secret
- `BLOB_READ_WRITE_TOKEN`: Vercel Blob API access token
- `HEARTBEAT_URL` (optional): URL for uptime monitoring

## Features

### Intelligent File Handling

The system implements several optimizations for efficient file handling:
1. **File Deduplication**: Before downloading a file, the system checks if an identical copy exists in the previous backup using SHA-256 hashing
2. **Large File Support**: Files larger than 150MB are uploaded using Dropbox's chunked upload API
3. **Conflict Resolution**: Automatically handles naming conflicts and duplicate files
4. **Folder Structure Preservation**: Maintains the original folder hierarchy from Vercel Blob

### Backup Retention

- Automatically cleans up backups older than 30 days
- Maintains backup metadata for tracking changes
- Removes duplicate files within backup folders

### Monitoring and Logging

The system provides comprehensive monitoring through:
1. **Rotating Logs**: Log files are automatically rotated when they reach 1MB, keeping the last 5 files
2. **Heartbeat Monitoring**: Optional integration with uptime monitoring services
3. **Detailed Metrics**: Tracks:
   - Number of files copied/downloaded
   - Total data transferred
   - Transfer speeds
   - Operation duration
   - Failed operations

### Error Handling

- Implements retry logic for network-related operations
- Gracefully handles API rate limits and timeouts
- Provides detailed error logging
- Maintains atomic operations where possible

## Backup Process

1. **Initialization**
   - Validates credentials and establishes API connections
   - Creates timestamped backup folder
   - Retrieves metadata from previous backup

2. **File Processing**
   - Lists all files in Vercel Blob
   - Creates necessary folder structure in Dropbox
   - For each file:
     - Calculates file hash
     - Checks for existence in previous backup
     - Either copies from previous backup or downloads from Vercel Blob
     - Handles upload to Dropbox with appropriate method based on file size

3. **Cleanup**
   - Removes backups older than retention period
   - Cleans up any duplicate files
   - Saves backup metadata

## Monitoring

### Metrics Tracked

The system tracks the following metrics for each backup:
- Duration
- Files copied from previous backup
- Files downloaded from blob
- Failed uploads
- Skipped items
- Total data transferred
- Average transfer speed
- Number of old backups deleted

### Logging

Logs are stored in `backup.log` with the following rotation policy:
- Maximum file size: 1MB
- Retained log files: 5
- Log format: `timestamp - log_level - message`

## Troubleshooting

Common issues and their solutions:

1. **Authentication Failures**
   - Verify environment variables are correctly set
   - Check token expiration dates
   - Ensure correct API permissions are granted

2. **Network Issues**
   - System automatically retries failed operations
   - Check network connectivity to both Vercel and Dropbox APIs
   - Verify firewall settings

3. **Storage Issues**
   - Ensure sufficient Dropbox storage space
   - Monitor API rate limits
   - Check file permissions

## Best Practices

1. **Monitoring**
   - Regularly check backup logs
   - Set up alerts for failed backups
   - Monitor storage usage trends

2. **Maintenance**
   - Periodically verify backup integrity
   - Review retention policies
   - Update API tokens before expiration

3. **Security**
   - Rotate API tokens regularly
   - Restrict access to environment variables
   - Monitor for unauthorized access

## Support

For issues or questions:
1. Check the logs for detailed error messages
2. Verify all environment variables are correctly set
3. Ensure network connectivity to both services
4. Review Dropbox and Vercel API status pages
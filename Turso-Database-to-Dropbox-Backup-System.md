This documentation covers the automated backup system that transfers data from a Turso SQLite database to Dropbox for secure, redundant storage.

## Overview

The backup system performs the following key functions:
- Automatically backs up all tables and data from Turso database to Dropbox
- Creates timestamped SQL backup files
- Implements proper SQLite transaction handling
- Maintains backup retention policies
- Provides detailed logging and monitoring

## Prerequisites

The system requires the following environment variables:
- `TURSO_DATABASE_URL`: URL of the Turso database
- `TURSO_AUTH_TOKEN`: Authentication token for Turso database access
- `DROPBOX_REFRESH_TOKEN`: OAuth refresh token for Dropbox API access
- `DROPBOX_APP_KEY`: Dropbox application key
- `DROPBOX_APP_SECRET`: Dropbox application secret
- `HEARTBEAT_URL` (optional): URL for uptime monitoring

## Features

### Database Backup Process

The system implements several optimizations for efficient database backup:
1. **Schema Preservation**: Captures complete table structures and data
2. **Transaction Management**: Uses proper BEGIN/COMMIT blocks for data consistency
3. **Large Table Handling**: Implements progress tracking and periodic commits for large tables
4. **Data Sanitization**: Properly escapes special characters in data

### Backup Retention

- Automatically cleans up backups older than 30 days
- Maintains backup metadata for tracking changes
- Organizes backups in timestamped folders

### Monitoring and Logging

The system provides comprehensive monitoring through:
1. **Rotating Logs**: Log files are automatically rotated when they reach 1MB, keeping the last 5 files
2. **Heartbeat Monitoring**: Optional integration with uptime monitoring services
3. **Detailed Metrics**: Tracks:
   - Backup duration
   - Total data size
   - Number of tables processed
   - Success/failure status
   - Number of old backups cleaned up

### Error Handling

- Implements proper exception handling
- Provides detailed error logging
- Ensures cleanup of temporary files
- Reports failures through heartbeat system

## Backup Process

1. **Initialization**
   - Validates credentials and establishes connections
   - Creates timestamped backup folder in Dropbox
   - Performs cleanup of old backups

2. **Database Processing**
   - Retrieves list of all tables
   - For each table:
     - Captures table schema
     - Exports all data with proper SQL formatting
     - Handles large tables with progress tracking
     - Implements periodic transaction commits

3. **Backup Storage**
   - Creates temporary SQL file
   - Uploads to Dropbox with timestamp
   - Saves backup metadata
   - Cleans up temporary files

## Monitoring

### Metrics Tracked

The system tracks the following metrics for each backup:
- Duration
- Total backup size
- Backup success status
- Number of old backups deleted
- Timestamp of operation

### Logging

Logs are stored in `db_backup.log` with the following rotation policy:
- Maximum file size: 1MB
- Retained log files: 5
- Log format: `timestamp - log_level - message`

## Troubleshooting

Common issues and their solutions:

1. **Authentication Failures**
   - Verify environment variables are correctly set
   - Check token expiration dates
   - Ensure correct API permissions are granted

2. **Database Connection Issues**
   - Verify Turso database URL and auth token
   - Check network connectivity
   - Review Turso service status

3. **Storage Issues**
   - Ensure sufficient Dropbox storage space
   - Monitor API rate limits
   - Check file permissions

## Best Practices

1. **Monitoring**
   - Regularly check backup logs
   - Set up alerts using the heartbeat system
   - Monitor backup sizes for unexpected changes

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
4. Review Dropbox and Turso API status pages

## Scheduling

The backup runs automatically:
- Every day at 1 AM UTC
- Can be manually triggered through GitHub Actions interface
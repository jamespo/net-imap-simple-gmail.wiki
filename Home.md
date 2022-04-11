# NAME

Net::IMAP::Simple::Gmail - Gmail specific support for Net::IMAP::Simple

# SYNOPSIS

    use Net::IMAP::Simple::Gmail;
    my $server = 'imap.gmail.com';
    my $imap = Net::IMAP::Simple::Gmail->new($server);
    
    $imap->login($user => $pass);
    
    my $nm = $imap->select('INBOX');

    for(my $i = 1; $i <= $nm; $i++) {
      # Get labels on message
      my $labels = $imap->get_labels($msg);
    }

# DESCRIPTION

This module is a subclass of [Net::IMAP::Simple::SSL](https://metacpan.org/pod/Net::IMAP::Simple::SSL) that
includes specific support for Gmail IMAP Extensions. Besides the gmail specific
methods the interface is identical.

# METHODS

- get\_labels

    my $labels = $imap->get\_labels($msgid);
    my $labels = $imap->get\_labels('1:4');

    If $msgid specifies one message (eg $msgid = 1), returns an arrayref of all labels on the message.

    If $msgid is a range of messages (eg $msgid eq '1:4'), returns a hashref of all msgids => arrayref of labels. 

- add\_labels

    $imap->add\_labels($msgid, qw{accounts job});

    Adds the labels to the selected message (labels must already exist).

- remove\_labels

    $imap->remove\_labels($msgid, qw{job});

    Removes the labels from the selected message.

- get\_threadids

    my $threadid = $imap->get\_threadids($msgid);
    my $threadids = $imap->get\_threadids('1:10');

    If $msgid specifies one message (eg $msgid = 1), returns a string containing the Gmail threadid.

    If $msgid is a range of messages (eg $msgid eq '1:4'), returns a hashref of all msgids => threadids;

- run\_search

    my $run\_search = $imap->run\_search('Perl');

    Returns an array of msgids matching the search terms.

# SEE ALSO

[Net::IMAP::Simple](https://metacpan.org/pod/Net::IMAP::Simple),
[perl](https://metacpan.org/pod/perl).

# AUTHOR

James Powell

# COPYRIGHT

    Copyright (c) 2013 James Powell.  All rights reserved.
    This module is free software; you can redistribute it and/or modify it
    under the same terms as Perl itself.
